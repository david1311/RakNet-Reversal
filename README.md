# raknet / rakpeer::send reversal.
**alright pretty much this is notes from what i have hit on the roblox version-ddf02245bdbb428c, how the chain works and where to find the rvas yourself**
all by static18 ;0

# what is raknet/rakpeer::send?
so roblox uses raknet under the hood you can say, for alot of their realtime traffic and everything the client wants to push an packet out it will eventually land in rakpeer::send.
so if you want to send your own packets, etc you'll need these:
- liv **rakpeer*** obj
- the actual **send** func ptr, from static vtable

how the chain is/and looks
```
task_scheduler -> job name (find an job that contains "net peer send") -> job + 0x1d0 -> rakpeer* -> {peer} = vtable -> vtable[20] -> rakpeer::send
```

# confirmed/current offsets for ddf02245bdbb428c ( + )
| thing | value | notes |
|---|---|---|
| `"net peer send"` string | ida ea around `0x5e1a2c8` | search this first |
| rakpeer vftable rva | `0x62019b8` | `??_7rakpeer@raknet@@6b@` |
| bitstream vftable rva | `0x6206860` | `??_7bitstream@raknet@@6b@` |
| send vtable index | `20` | slot on rakpeer vftable |
| job → peer | `+0x1d0` | under the net peer send job |
| bitstream bits used | `+0x10` | |
| bitstream data* | `+0x20` | null → use inline |
| bitstream inline | `+0x29` | |

send calling convention (x64, what the old repo used / what we hook):

```cpp
// rcx = rakpeer*
// rdx = bitstream* (sometimes bitstream**)
// r8  = priority
// r9  = reliability
// stack = orderingchannel, systemidentifier, broadcast, ...
```

physics-ish packets are usually unreliable (rel 0/1). thats why serverside desync can drop those and keep tiny acks alive instead of hard-killing the whole connection.

## how you get the string / rva yourself

### 1. find the job string in ida

1. open your decrypted roblox binary in ida
2. `shift+f12` (strings window)
3. search: `net peer send`
4. also try: `network_sendoutgoing`, `sendoutgoing`
5. double click the string → you want the ea (like `0x5e1a2c8`)
6. `x` on it → see who references it (job registration / packetjob ctor area)

that string is how you know youre looking at the right job at runtime. in blade we walk taskscheduler jobs and match the name (careful: job names are msvc `std::string` with sso, short names sit inline not behind a pointer).

### 2. get rakpeer vftable rva

easiest paths:

**a) rtti / typeinfo name**
- search strings for `rakpeer` or `rakpeer@raknet`
- follow to rtti / complete object locator → vftable
- or search names for `??_7rakpeer@raknet@@6b@`

**b) if you already have a peer pointer live**
- read `[peer]` → thats the vtable va
- rva = va - module_base

**c) ida python-ish mental checklist**
- find vftable ea
- rva = vftable_ea (if idb is rebased to 0) OR `ea - idaapi.get_imagebase()`
- for us it was `0x62019b8`

same idea for bitstream: `??_7bitstream@raknet@@6b@` → `0x6206860`

### 3. find which vtable slot is send

once you have the rakpeer vftable:

1. go to the vftable in ida
2. dump slots 0..40 (each is 8 bytes)
3. for each function pointer, look at size / xrefs / args
4. send is a fat network function, lots of callers, takes bitstream-ish args
5. on this build it was **index 20**

quick ida snippet vibe:

```python
# vft = rakpeer vftable ea
for i in range(40):
    fn = get_qword(vft + i*8)
    print(i, hex(fn), get_func_name(fn))
```

youre looking for the one that smells like send (bitstream, priority, reliability). cross check with the outdated repo saying slot 20 — if it still lines up youre good, if not recount.

### 4. find job → peer offset (+0x1d0)

dont guess from ida alone if you can dump live:

1. resolve taskscheduler → walk jobs
2. find job whose name contains `net peer send`
3. scan job+0x00 .. job+0x400 for a pointer whose `[ptr]` == `module + rakpeer_vftable`
4. the offset that hits is your `net_peer_send_job_to_peer`

we dumped it as **`+0x1d0`**.

blade can do this with `blade_dump_only=1` style dump (see `src/rbx/raknet/dump.cpp`) — thats the move after updates instead of staring at ida for 2 hours.

### 5. convert anything to rva

```
rva = address - roblox_module_base
```

in ida if base is 0, the ea *is* the rva.
in cheat engine / live: module base from `getmodulehandle` / toolhelp, subtract.

put rvas in `offsets.h`, never hardcode absolute vas.

---

## runtime resolve (what blade does)

```
1. find job "net peer send"
2. peer = read<u64>(job + 0x1d0)
3. expected_vt = module + 0x62019b8
4. if [peer] != expected_vt → restore it (leftover hooks from last run are real)
5. send = read<u64>(expected_vt + 20*8)
```

important: always take send from the **static .rdata vtable**, not whatever the objects vptr is pointing at right now. if you previously swapped vptr to a cave stub and crashed, peer can still be poisoned next attach.

## bitstream read (for logging / filter)

when send gets called:

- try `rdx` as `bitstream*`
- if bits @ +0x10 look insane, try `[rdx]` as `bitstream**`
- bits = `*(u32*)(bs + 0x10)`
- data = `*(u8**)(bs + 0x20)` ; if null use `bs + 0x29`
- first byte of data ≈ packet id (when not encrypted into sludge)

our serverside desync keeps tiny packets (acks) and drops unreliable / large ones so you stay connected but server stops getting your physics. hard drop-all = no internet feel. yk.

## hook notes (hyperion / practical)

stuff that died instantly for us:
- `virtualprotect` on roblox `.rdata` vtable
- inline patch on `send` `.text`
- heap allocated shadow vtable

what worked:
- copy ~128 vtable slots into a **system dll code cave** (winsta/sechost/etc)
- swap only the peer objects vptr to the fake vtable
- fake slot[20] → your stub → jmp original send
- control block in a normal remote alloc (rw, not rx)

same energy as the remote_invoke cave pattern.

## update checklist (next roblox push)

1. ida → string `net peer send` still there?
2. rtti → new `??_7rakpeer@raknet@@6b@` rva
3. vtable[20] still send? (recount if unsure)
4. live dump job+? → peer (rescan 0x00..0x400)
5. bitstream +0x10 / +0x20 / +0x29 still sane? (log bits + first byte while walking)
6. poke offsets.h, rebuild blade (`output\blade.exe`, intermediate folder, done)

---

## strings you should search

```
net peer send
network_sendoutgoing
sendoutgoing
rakpeer
??_7rakpeer@raknet@@6b@
??_7bitstream@raknet@@6b@
```

if those move or get hashed/obfuscated harder you fall back to: find any job that owns a pointer to the rakpeer vftable and work backwards.

thats all i guess.
