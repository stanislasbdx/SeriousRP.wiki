There are two kinds of money. The **account** is the Vault balance: what the player has at the bank, with no item in their inventory. **Cash** is physical. It sits in the inventory as coins and bills, and it can be stolen, dropped, or lost like any other item.

Cash has to be enabled. The default pieces are a 1 coin, a 2 coin, then bills of 5, 10, 20, 50, 100, 200, and 500. Players get them by withdrawing at an ATM. Staff can also turn account money into cash for someone.

## Wallet

A wallet is a craft: leather around a piece of paper. Hold it in the main hand and right-click to open it. Only coins and bills go inside. Close it and they stay in the wallet instead of filling the inventory. The wallet glows when it holds cash.

The usual size is 18 slots. Some players can craft a smaller or a larger one. Craft them one at a time.

Loose cash and cash inside wallets both count as what you have on you. An ATM deposit can take from either. A withdraw always gives loose bills and coins.

## Two ways to run the machines

**Classic.** Deposit turns the cash you are holding into account money. Withdraw does the opposite.

**Advanced bank.** Turn on `Economy.Cash.AdvancedBank`. The ATM only moves money that is physically inside a cassette. Players fill and empty those cassettes at a bank vault, and a pilot board shows the network.

## Place an ATM

Put a sign and write `[sATM]` on the first line.

Creating one can cost account money. The price is `CreateCost` in the config (150 by default). Set it to 0 to make them free.

Players standing nearby see their own account and the cash in their pocket on the sign.

## Use an ATM

Right-click the sign.

- **Deposit** moves cash from your pocket and your wallets to your account.
- **Withdraw** does the reverse and gives you loose coins and bills.
- **Group** and **Break** only change the loose cash you are holding, not what is inside a wallet: larger notes, or smaller change.

Amounts are the presets, everything you can move, or a custom number typed in chat. `cancel` aborts that prompt.

### Rename

The owner sees **Rename this ATM** in the menu. Staff who are allowed to rename any machine see it too. Type a name of up to 15 characters.
It shows on the sign, in the ATM window, and on the pilot board. An ATM with no name is listed by its place in the world.

### Remove

Break the sign once and you get a confirm message. Break it again within 10 seconds. If cassettes were installed, they drop.

## Cassettes

Only with advanced bank on, to activate this mechanic set `Economy.Cash.AdvancedBank` to `true`, then reload or restart.

Anyone can craft one: iron in the corners, iron ingots in a cross shape, and a barrel in the middle. The item is named like `Cassette #f4de5`. That short id is the one written in the ATM log, so you can follow a cassette when it is installed, removed, filled, emptied, or wiped.

### Lock and open

Right-click the cassette in the air, not on a sign.

The first time, chat asks for a 4-digit code. Later, the same code opens it. `cancel` aborts.

Inside, it works like a wallet. Put bills in, take bills out, close it to save. It cannot hold more than its capacity. If it is very full, take some bills out and open it again to reach the rest.

Three wrong codes destroy the money inside.

A cassette glows only when it actually holds cash.

### Load an ATM

Open the ATM as someone allowed to service it. The bottom row is the cassette slots (up to 8, set by `CassetteSlots`). The bottom-right slot is only a total, not a slot.

Drag a cassette from your inventory into an empty slot. Drag it back out to take it. Other players still use the ATM, they just cannot touch that row.

Without a cassette, deposit and withdraw are refused. A deposit fills the cassettes, then credits the player. A withdraw takes cash out of the cassettes, then debits the player. A full machine refuses more deposits. An empty one refuses withdrawals.

## Bank vault

Put a sign with `[sBank]` as first line. Only with advanced bank on.

The first person to open it chooses a 4-digit code for that vault.

Drop a cassette in the slot in the middle, then either:

- empty it into the bank ;
- fill it from the bank, for a chosen amount or until the cassette is full.

Closing the vault gives the cassette back.

Break works like an ATM: confirm within 10 seconds, whatever is still in the vault drops as bills.

A usual run for your server: pull the cassette out of the ATM, empty or fill it at the bank, put it back.

## Pilot board

Sign, first line `[sPilot]`. Right-click for the list of ATMs.

You can see the machine that you own by placing a sign with `[sPilot]`. Players who has the permission can see the whole network see every ATM. Each line is the ATM name, or its place in the world, and how much cash is in its cassettes. A machine with no cassette is marked as empty.
