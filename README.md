# base221tllimport time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20
EARLY_LIMIT = 10
REPEAT_THRESHOLD = 3


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Detecting repeat early buyers...\n")

    last_block = w3.eth.block_number

    # token -> first wallets seen
    token_early_wallets = defaultdict(list)

    # wallet -> count of early appearances
    wallet_scores = defaultdict(int)

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                from_block = current_block - WINDOW_BLOCKS
                to_block = current_block

                logs = w3.eth.get_logs({
                    "fromBlock": from_block,
                    "toBlock": to_block,
                    "topics": [TRANSFER_TOPIC]
                })

                token_early_wallets.clear()

                for log in logs:

                    token = log["address"]
                    to_addr = decode_address(log["topics"][2])

                    wallets = token_early_wallets[token]

                    if (
                        to_addr not in wallets
                        and len(wallets) < EARLY_LIMIT
                    ):
                        wallets.append(to_addr)

                for token, wallets in token_early_wallets.items():

                    for wallet in wallets:
                        wallet_scores[wallet] += 1

                print(f"\nBlocks {from_block} → {to_block}")

                for wallet, score in wallet_scores.items():

                    if score >= REPEAT_THRESHOLD:

                        print("🎯 Repeat Early Buyer")
                        print("Wallet:", wallet)
                        print("Early appearances:", score)
                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
