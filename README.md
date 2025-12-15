# WBTC–USDC Lending Protocol — UI/UX Specification

A comprehensive design guide for the frontend interface of the lending protocol.

---

## Overview

The protocol allows users to:
1. **Supply USDC** — earn interest on deposited stablecoins
2. **Borrow USDC** — take loans against WBTC collateral
3. **Manage Collateral** — add/remove WBTC to secure loans
4. **Liquidate** — repay undercollateralized positions for a bonus

---

## User Roles

| Role | Description |
|------|-------------|
| **Supplier** | Deposits USDC to earn yield |
| **Borrower** | Deposits WBTC collateral and borrows USDC |
| **Liquidator** | Repays bad debt and receives collateral + bonus |

---

## Screens

### 1. Dashboard (Home)

**Purpose:** Overview of user's position and market stats.

**Layout:**

```
┌─────────────────────────────────────────────────────────┐
│  WBTC-USDC Lending Protocol              [Connect Wallet]│
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Your Supply    │  │  Your Borrow    │              │
│  │  $12,500.00     │  │  $3,200.00      │              │
│  │  USDC           │  │  USDC           │              │
│  └─────────────────┘  └─────────────────┘              │
│                                                         │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  Your Collateral│  │  Health Factor  │              │
│  │  0.15 WBTC      │  │  ████████░░ 2.4 │              │
│  │  ≈ $15,000      │  │  Safe           │              │
│  └─────────────────┘  └─────────────────┘              │
│                                                         │
│  ─────────────────────────────────────────────────────  │
│                                                         │
│  Market Statistics                                      │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Total Supply   │ Total Borrow  │ Utilization   │   │
│  │ $1,250,000     │ $875,000      │ 70%           │   │
│  ├─────────────────────────────────────────────────┤   │
│  │ Supply APY     │ Borrow APY    │ WBTC Price    │   │
│  │ 4.2%           │ 6.8%          │ $98,500       │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  [Deposit]  [Withdraw]  [Borrow]  [Repay]              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Data Fields:**
- `Your Supply` — user's USDC deposit (shares × exchange rate)
- `Your Borrow` — outstanding loan + accrued interest
- `Your Collateral` — WBTC balance locked in protocol
- `Health Factor` — collateral value / (borrow × liquidation threshold)
- `Total Supply` — protocol-wide USDC deposits
- `Total Borrow` — protocol-wide outstanding loans
- `Utilization` — totalBorrow / totalSupply × 100%
- `Supply APY` — current interest rate for suppliers
- `Borrow APY` — current interest rate for borrowers
- `WBTC Price` — current oracle price

**Health Factor Colors:**
- Green (> 2.0): Safe
- Yellow (1.5 – 2.0): Caution
- Orange (1.2 – 1.5): Warning
- Red (< 1.2): Danger (near liquidation)

---

### 2. Deposit Screen

**Purpose:** Supply USDC to earn interest.

```
┌─────────────────────────────────────────┐
│  Deposit USDC                      [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [        1000        ] USDC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Wallet Balance: 5,000.00 USDC         │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  Transaction Summary                    │
│  ├─ You will receive: ~998.5 shares    │
│  ├─ Current APY: 4.2%                  │
│  └─ Exchange Rate: 1.0015 USDC/share   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │         [Approve USDC]          │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │           [Deposit]             │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Flow:**
1. User enters USDC amount
2. Click "Approve USDC" (if allowance < amount)
3. Click "Deposit" to execute
4. Success: show tx hash, update balances

**Validation:**
- Amount > 0
- Amount ≤ wallet balance
- Amount ≤ remaining supply cap (if set)

---

### 3. Withdraw Screen

**Purpose:** Redeem USDC from deposits.

```
┌─────────────────────────────────────────┐
│  Withdraw USDC                     [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [         500        ] USDC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Your Deposits: 12,500.00 USDC         │
│  Available Liquidity: 375,000 USDC     │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  Transaction Summary                    │
│  ├─ Shares to burn: ~499.25            │
│  └─ You will receive: 500.00 USDC      │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │          [Withdraw]             │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Validation:**
- Amount > 0
- Amount ≤ user's deposit value
- Amount ≤ available liquidity (totalSupply - totalBorrow)

---

### 4. Add Collateral Screen

**Purpose:** Lock WBTC to enable borrowing.

```
┌─────────────────────────────────────────┐
│  Add Collateral                    [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [        0.05        ] WBTC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Wallet Balance: 0.25 WBTC             │
│  Current Collateral: 0.15 WBTC         │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  After Transaction                      │
│  ├─ Total Collateral: 0.20 WBTC        │
│  ├─ Collateral Value: $19,700          │
│  └─ New Borrow Limit: $13,790          │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │         [Approve WBTC]          │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │        [Add Collateral]         │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Calculations:**
- Collateral Value = WBTC amount × oracle price
- Borrow Limit = Collateral Value × collateralFactor (e.g., 70%)

---

### 5. Remove Collateral Screen

**Purpose:** Withdraw WBTC collateral (if health allows).

```
┌─────────────────────────────────────────┐
│  Remove Collateral                 [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [        0.02        ] WBTC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Current Collateral: 0.20 WBTC         │
│  Outstanding Borrow: $3,200            │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  After Transaction                      │
│  ├─ Remaining Collateral: 0.18 WBTC    │
│  ├─ Health Factor: 2.4 → 2.1           │
│  └─ Status: ✓ Safe                     │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │       [Remove Collateral]       │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Validation:**
- After removal, health factor must remain > 1.0
- Show warning if health factor drops below 1.5

---

### 6. Borrow Screen

**Purpose:** Take a USDC loan against collateral.

```
┌─────────────────────────────────────────┐
│  Borrow USDC                       [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [        2000        ] USDC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Borrow Limit: $10,590                 │
│  Already Borrowed: $3,200              │
│  Available to Borrow: $7,390           │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  After Transaction                      │
│  ├─ Total Borrow: $5,200               │
│  ├─ Health Factor: 2.4 → 1.8           │
│  ├─ Borrow APY: 6.8%                   │
│  └─ Daily Interest: ~$0.97             │
│                                         │
│  ⚠️ Liquidation occurs at HF < 1.0      │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │            [Borrow]             │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Validation:**
- User must have collateral deposited
- Amount ≤ available borrow capacity
- Amount ≤ protocol liquidity
- Amount ≤ remaining borrow cap (if set)

---

### 7. Repay Screen

**Purpose:** Pay back borrowed USDC.

```
┌─────────────────────────────────────────┐
│  Repay USDC                        [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Amount                                 │
│  ┌─────────────────────────────────┐   │
│  │ [        1000        ] USDC     │   │
│  │              [25%] [50%] [MAX]  │   │
│  └─────────────────────────────────┘   │
│                                         │
│  Outstanding Debt: $5,234.56           │
│  Wallet Balance: 8,000.00 USDC         │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  After Transaction                      │
│  ├─ Remaining Debt: $4,234.56          │
│  ├─ Health Factor: 1.8 → 2.2           │
│  └─ Interest Saved: ~$0.19/day         │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │         [Approve USDC]          │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │            [Repay]              │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

**Quick Actions:**
- 25% / 50% / MAX buttons for common amounts
- MAX = full outstanding debt (including accrued interest)

---

### 8. Liquidations Screen

**Purpose:** View and execute liquidations on undercollateralized positions.

```
┌─────────────────────────────────────────────────────────┐
│  Liquidation Opportunities                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Your USDC Balance: 50,000 USDC                        │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Address      │ Debt    │ Collateral │ HF   │    │   │
│  ├─────────────────────────────────────────────────┤   │
│  │ 0x1a2b...3c4d│ $8,500  │ 0.09 WBTC  │ 0.92 │[→]│   │
│  │ 0x5e6f...7g8h│ $12,200 │ 0.13 WBTC  │ 0.88 │[→]│   │
│  │ 0x9i0j...1k2l│ $3,400  │ 0.04 WBTC  │ 0.95 │[→]│   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  Liquidation Bonus: 6.5%                               │
│  Close Factor: 40% (max repayable per liquidation)     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Liquidation Detail Modal:**

```
┌─────────────────────────────────────────┐
│  Liquidate Position                [X]  │
├─────────────────────────────────────────┤
│                                         │
│  Borrower: 0x1a2b...3c4d               │
│  Health Factor: 0.92                    │
│                                         │
│  Position Details                       │
│  ├─ Total Debt: $8,500                 │
│  ├─ Collateral: 0.09 WBTC ($8,865)     │
│  └─ Max Repayable: $3,400 (40%)        │
│                                         │
│  ─────────────────────────────────────  │
│                                         │
│  Repay Amount                           │
│  ┌─────────────────────────────────┐   │
│  │ [        3400        ] USDC     │   │
│  │                         [MAX]   │   │
│  └─────────────────────────────────┘   │
│                                         │
│  You Will Receive                       │
│  ├─ WBTC Amount: 0.0368 WBTC           │
│  ├─ WBTC Value: $3,621                 │
│  └─ Your Profit: $221 (6.5%)           │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │         [Approve USDC]          │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │          [Liquidate]            │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

---

### 9. Transaction History

**Purpose:** View past user transactions.

```
┌─────────────────────────────────────────────────────────┐
│  Transaction History                                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Filter: [All ▼]  [Deposits] [Withdraws] [Borrows] ... │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Type     │ Amount      │ Date       │ Status   │   │
│  ├─────────────────────────────────────────────────┤   │
│  │ Deposit  │ +1,000 USDC │ Dec 14     │ ✓ Done   │   │
│  │ Borrow   │ -2,000 USDC │ Dec 13     │ ✓ Done   │   │
│  │ Collat+  │ +0.05 WBTC  │ Dec 13     │ ✓ Done   │   │
│  │ Repay    │ +500 USDC   │ Dec 10     │ ✓ Done   │   │
│  │ Withdraw │ -200 USDC   │ Dec 8      │ ✓ Done   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  [Load More]                                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Transaction Types:**
- Deposit / Withdraw (USDC supply)
- AddCollateral / RemoveCollateral (WBTC)
- Borrow / Repay (USDC loans)
- Liquidate (liquidation events)

---

## UI Components

### Health Factor Indicator

```
Safe:     ████████████░░░░ 2.4  (green)
Caution:  ████████░░░░░░░░ 1.7  (yellow)
Warning:  █████░░░░░░░░░░░ 1.3  (orange)
Danger:   ███░░░░░░░░░░░░░ 1.05 (red, pulsing)
```

### Amount Input

```
┌─────────────────────────────────────┐
│ [      0.00      ]  USDC   [MAX]   │
│ ≈ $0.00 USD                        │
└─────────────────────────────────────┘
```

Features:
- Numeric input with decimal support
- Token symbol display
- MAX button to fill maximum amount
- USD equivalent below

### Action Button States

| State | Appearance |
|-------|------------|
| Default | Solid primary color, enabled |
| Hover | Slightly lighter, cursor pointer |
| Loading | Spinner, disabled, "Confirming..." |
| Disabled | Grayed out, no interaction |
| Success | Green checkmark, brief flash |
| Error | Red, shake animation |

### Wallet Connection

```
Not Connected:  [Connect Wallet]
Connected:      [0x1a2b...3c4d ▼]
                  └─ Disconnect
                  └─ View on Explorer
```

---

## Error Messages

| Code | User Message |
|------|--------------|
| NOT_INITIALIZED | Protocol not ready. Please try later. |
| PAUSED | Protocol is paused. Withdrawals only. |
| BAD_PARAMS | Invalid input. Please check your values. |
| NOT_ADMIN | Admin access required. |
| INSUFFICIENT_LIQUIDITY | Not enough liquidity. Try a smaller amount. |
| INSUFFICIENT_COLLATERAL | Add more collateral or reduce borrow. |
| EXCEEDS_SUPPLY_CAP | Supply cap reached. |
| EXCEEDS_BORROW_CAP | Borrow cap reached. |
| STALE_PRICE | Price feed outdated. Please wait. |
| ZERO_PRICE | Oracle error. Contact support. |
| BORROW_NOT_ALLOWED | Cannot borrow. Check collateral. |
| WITHDRAW_NOT_ALLOWED | Cannot withdraw. Repay loan first. |
| LIQUIDATION_NOT_ALLOWED | Position is healthy. |
| EXCEEDS_CLOSE_FACTOR | Reduce liquidation amount. |

---

## Responsive Breakpoints

| Device | Width | Layout |
|--------|-------|--------|
| Mobile | < 640px | Single column, stacked cards |
| Tablet | 640-1024px | Two columns |
| Desktop | > 1024px | Full layout as shown |

---

## Color Palette (Suggested)

| Element | Light Mode | Dark Mode |
|---------|------------|-----------|
| Background | #FFFFFF | #1A1A2E |
| Card Background | #F5F5F5 | #252542 |
| Primary Action | #3B82F6 | #60A5FA |
| Success | #10B981 | #34D399 |
| Warning | #F59E0B | #FBBF24 |
| Danger | #EF4444 | #F87171 |
| Text Primary | #1F2937 | #F9FAFB |
| Text Secondary | #6B7280 | #9CA3AF |

---

## Accessibility

- All interactive elements must be keyboard accessible
- Color contrast ratio ≥ 4.5:1 for text
- Form inputs must have visible labels
- Loading states must be announced to screen readers
- Error messages linked to inputs via aria-describedby

---

## Animation Guidelines

- Transitions: 150-200ms ease-out
- Modal open: fade + scale from 95% to 100%
- Button hover: subtle lift (translateY -1px)
- Loading spinner: continuous rotation
- Success checkmark: draw animation
- Error: horizontal shake (3 cycles)

---

## Data Refresh

| Data | Refresh Interval |
|------|------------------|
| Oracle Price | 30 seconds |
| User Balances | On tx confirm + 60 seconds |
| Market Stats | 60 seconds |
| Health Factor | Real-time calculation |
| Liquidation List | 30 seconds |
