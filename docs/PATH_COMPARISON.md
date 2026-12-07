# Why Quartus Reports Different Endpoint Than rtlflow

## Your Question

**Why does Quartus report:**
```
stb_lsu_ld_fwd_ls2 → ld_fwd_ls2 → lsu_ls3_en → lsu_addr_ls3_reg.en
```

**Instead of rtlflow's:**
```
stb_lsu_ld_fwd_ls2 → ld_block_ls2 → ld_issue_ls2 → biu_rd_req_in
```

**Which path is longer?**

---

## Answer Summary

### Path Lengths

| Path | Endpoint | Type | Depth (rtlflow) | Critical? |
|------|----------|------|-----------------|-----------|
| **Path 1 (Quartus)** | `lsu_addr_ls3_reg.en` | Register input | **34 levels** | ✓ Fmax-critical |
| **Path 2 (rtlflow)** | `biu_rd_req_in` | Combinational output | **36 levels** | ⚠️ May be relaxed |

**Path 2 is 2 levels LONGER (36 vs 34), but Quartus reports Path 1 as the critical path.**

---

## Why Quartus Picked the Shorter Path

### Quartus Timing Analysis Focus

Quartus **prioritizes register-to-register paths** because:

1. **Register setup time is non-negotiable**
   - Data must be stable before the clock edge
   - Violations cause functional failures (not just slow operation)

2. **Determines maximum Fmax**
   - Clock period = longest register-to-register path + setup time
   - This is what limits your design frequency

3. **Same clock domain requirement**
   - Both source and destination clocked by same edge
   - Must complete within ONE clock cycle

### Path Type Comparison

#### Path 1: Register-to-Register (Quartus reports this)
```
s_vppn_g (register output)
  ↓ [34 logic levels]
lsu_addr_ls3_reg.en (register input)
  ↓ [register clocks on same edge]
lsu_addr_ls3 (register output)
```

**Timing constraint:**
```
Tclk > Tco(s_vppn_g) + Tlogic(34 levels) + Tsetup(lsu_addr_ls3_reg)
```

For 75 MHz (13.333 ns period):
- If path takes 28.588 ns → **FAIL** (needs 2 cycles)

#### Path 2: Register-to-Output (rtlflow reports this)
```
s_vppn_g (register output)
  ↓ [36 logic levels]
biu_rd_req_in (combinational output to BIU module)
```

**Timing constraint:**
- Depends on how BIU samples this signal
- May be async handshake (not same-cycle)
- May have additional pipeline stage
- May be in different clock domain

---

## Detailed Path Breakdown

### Common Portion (both paths)

```
s_asid_g (reg, depth=0)
  ↓ [+7 levels: TLB match comparators]
u_dtlb.match (depth=7)
  ↓ [+6 levels: priority encoder]
u_dtlb.u_enc32.i_high (depth=12-14)
  ↓ [+7 levels: 32:1 mux]
tlb_s_pfn (depth=21)
  ↓ [+3 levels: address mux]
lsu_paddr_ls2 (depth=24)
  ↓ [+3 levels: mask generation]
lsu_ld_mask_ls2 (depth=27)
  ↓ [+4 levels: store buffer compare]
u_stb.ld_cmp[0].ovl / u_stb.cover (depth=28-31)
  ↓ [+1 level: forward decision]
stb_lsu_ld_fwd_ls2 (depth=32)
```

### Path 1 Divergence (Quartus - Register Enable)

```
stb_lsu_ld_fwd_ls2 (depth=32)
  ↓ [+1 level: OR with pending load]
ld_fwd_ls2 (depth=33)
  ↓ [+1 level: OR with bus ack]
lsu_ls3_en (depth=34)
  ↓ [register enable signal]
lsu_addr_ls3_reg.en
```

**Code (c7blsu.v):**
```verilog
// Line ~585: Load forwarding decision
wire ld_fwd_ls2 = ld_pend_ls2 & ~lsu_so_ls2 & stb_lsu_ld_hit_ls2 & stb_lsu_ld_fwd_ls2;

// Line ~947: LS3 register enable
wire lsu_ls3_en = biu_lsu_rd_ack_ls2 | ld_fwd_ls2;

// Lines ~962-966: Critical path END
dffe_ns #(32) lsu_addr_ls3_reg (
   .din (lsu_addr_ls2),
   .clk (clk),
   .en  (lsu_ls3_en),   // ← Must be stable before clock edge
   .q   (lsu_addr_ls3)
);
```

**Why critical:**
- `lsu_ls3_en` must be stable BEFORE the clock edge
- Determines if LS3 register captures data this cycle
- Directly affects pipeline progress

### Path 2 Divergence (rtlflow - Bus Request)

```
stb_lsu_ld_fwd_ls2 (depth=32)
  ↓ [+2 levels: load blocking logic]
ld_block_ls2 (depth=34)
  ↓ [+1 level: load issue decision]
ld_issue_ls2 (depth=35)
  ↓ [+1 level: bus request generation]
biu_rd_req_in (depth=36)
  ↓ [goes to BIU - Bus Interface Unit]
```

**Code (c7blsu.v):**
```verilog
// Load blocking conditions
wire ld_block_ls2 = ...stb_lsu_ld_fwd_ls2 | stb_lsu_empty...;

// Load issue decision
wire ld_issue_ls2 = lsu_valid_ls2 & lsu_load_ls2 & ~ld_block_ls2 & ~ld_fwd_ls2;

// Bus read request
assign biu_rd_req_in = (ld_issue_ls2 & ~biu_lsu_rd_ack_ls2) | biu_rd_req_q;
```

**Why potentially relaxed:**
- `biu_rd_req_in` goes to external BIU module
- BIU likely has its own input registers
- May use async handshake protocol
- Cross-module timing can have additional margin

---

## Which Path Actually Limits Fmax?

### Path 1 (34 levels → register) **LIMITS FMAX**

This determines your maximum clock frequency:
```
Max Fmax = 1 / (34 levels × ~0.84ns/level + setup time)
         = 1 / (28.5ns + setup)
         ≈ 35 MHz
```

**This matches your Quartus report:**
- Target: 75 MHz (13.333 ns)
- Actual: 34.83 MHz
- Slack: -15.378 ns

### Path 2 (36 levels → output) **MAY NOT LIMIT FMAX**

If BIU has input register:
```
Cycle N:   TLB logic → biu_rd_req_in (36 levels, can take >1 cycle)
Cycle N+1: BIU samples biu_rd_req_in into input register
```

This is a **multi-cycle path** - allowed to take 2 cycles if needed.

---

## Why rtlflow Shows Path 2

rtlflow finds the **longest combinational path** regardless of endpoint type:

```python
# rtlflow algorithm
max_depth = max(n.depth for n in nodes)
endpoint = find_node_with_depth(max_depth)
# Returns: biu_rd_req_in (36 levels) ✓
```

It doesn't distinguish:
- Register inputs (Fmax-critical)
- Combinational outputs (may be relaxed)

### Quartus Timing Analysis

Quartus analyzes **all paths** but reports **worst register-to-register** first:

```
Analysis order:
1. Register-to-register paths (clock domain analysis)
2. Register-to-output paths (output delay analysis)
3. Input-to-register paths (input delay analysis)
4. Input-to-output paths (combinational delay)
```

**Most critical:** Register-to-register (determines Fmax)

---

## Verification

Let me check your timing report from `critical_path_analysis.md`:

**From your timing report:**
```
Worst path (slack: -15.378 ns):
  From: c7btlb|s_vppn_g[10]
  To:   c7blsu|lsu_addr_ls3_reg|q[2]
  Data delay: 28.588 ns
```

**Endpoint:** `lsu_addr_ls3_reg|q[2]` ← This is a **register**

**Confirms:** Quartus picked the register-to-register path, not the output path.

---

## Practical Implications

### For Your Design

**Both paths are problems:**

1. **Path 1 (34 levels → register): BLOCKS YOUR FMAX**
   - Current: 34.83 MHz
   - Target: 75 MHz
   - **MUST FIX** to meet timing

2. **Path 2 (36 levels → output): MAY BE OK**
   - If BIU has input register, can be multi-cycle
   - If not, also needs fixing
   - Check BIU interface spec

### Fixing Strategy

**Priority 1:** Fix Path 1 (register-to-register)
```verilog
// Remove these registered TLB inputs:
reg s_vld_g;
reg [18:0] s_vppn_g;      // ← Remove
reg s_odd_page_g;
reg [9:0] s_asid_g;       // ← Remove
```

This will:
- Distribute logic across pipeline stages
- Reduce single-cycle path from 34 → ~15 levels
- Should achieve 75 MHz

**Priority 2:** Check if Path 2 needs fixing
- Examine BIU interface timing requirements
- If single-cycle, may need additional pipelining
- If multi-cycle, Path 1 fix is sufficient

---

## Summary Table

| Aspect | Path 1 (Quartus) | Path 2 (rtlflow) |
|--------|------------------|------------------|
| **Endpoint** | lsu_addr_ls3_reg.en | biu_rd_req_in |
| **Type** | Register input | Combinational output |
| **Depth** | 34 levels | 36 levels |
| **Which longer?** | No | **Yes (+2)** |
| **Limits Fmax?** | **YES** | Maybe not |
| **Must fix?** | **YES** | Depends on BIU |
| **Quartus reports?** | **YES (worst reg-to-reg)** | No (not reg-to-reg) |

---

## Conclusion

**Q: Which path is longer?**  
**A:** Path 2 (biu_rd_req_in) is 2 levels longer (36 vs 34)

**Q: Why does Quartus report the shorter path?**  
**A:** Because Path 1 ends at a **register input**, which is Fmax-critical. Path 2 ends at a **module output**, which may have relaxed timing.

**Both tools are correct:**
- **rtlflow** finds the longest combinational path (36 levels)
- **Quartus** reports the worst Fmax-limiting path (34 levels to register)

**Action:** Fix the TLB registered inputs to solve both paths.
