Most of the Silicoin RPC Interface are the same with Chia RPC Interface, you can find reference in [Chia Reference](https://github.com/Chia-Network/chia-blockchain/wiki/RPC-Interfaces)

# For Example

## Request

```
curl --insecure --cert ~/.silicoin/mainnet/config/ssl/full_node/private_full_node.crt \
--key ~/.silicoin/mainnet/config/ssl/full_node/private_full_node.key \
-d '{}' -H "Content-Type: application/json" -X POST https://localhost:10555/get_blockchain_state | python -m json.tool
```

## Response:

```
{
    "blockchain_state": {
        "difficulty": 32000,
        "genesis_challenge_initialized": true,
        "mempool_size": 1,
        "peak": {
            "challenge_block_info_hash": "0x9039a48e9226f99e620e6fa9c54c8744315dc97d45b3b25312187b11296ee24f",
            "challenge_vdf_output": {
                "data": "0x0000fab97c19f1f441adebb9941cc2342c1f1e1e0cf6aade59da19f784aeed8f166127a502f73d3095eb6d2b5c1b45d17d7d728393846e059c1e45ff0691bf321502abf2dde879648021a9abdbd15feb1158d327a43aeae7c10fde120db5c3238800110e"
            },
            "deficit": 0,
            "farmer_puzzle_hash": "0x8f56851a3fa462d60301189af7bdad64c54c740185217314ce6f2a578da76058",
            "fees": null,
            "finished_challenge_slot_hashes": null,
            "finished_infused_challenge_slot_hashes": null,
            "finished_reward_slot_hashes": null,
            "header_hash": "0x6b45582622a17cae021ef7c14639ac01823d93225629fb5efb0b0140862a7d65",
            "height": 437120,
            "infused_challenge_vdf_output": {
                "data": "0x02000c06b1e582c42c1364e5329e1405cacadf7096c695de5b6deaeb711073e539aa8ed733643188a4e62cf667ecec29ebdc8d14220dd89c1930677395b81d3a6306530a9751cf9d5c61a0dea1c4c67288e18b103df155a00e3ded372579fde2e40d0200"
            },
            "overflow": false,
            "pool_puzzle_hash": "0x8f56851a3fa462d60301189af7bdad64c54c740185217314ce6f2a578da76058",
            "prev_hash": "0x331b9e013b9d541bce9ba2b404034cf98c838a599dd2ad2a9c7da315c9f768f5",
            "prev_transaction_block_hash": null,
            "prev_transaction_block_height": 437119,
            "required_iters": 721211,
            "reward_claims_incorporated": null,
            "reward_infusion_new_challenge": "0x72be8028a5c1c3e7baec64b2d4d8bee22fa8f847ae073e7e33d7268b34e4605e",
            "signage_point_index": 60,
            "sub_epoch_summary_included": null,
            "sub_slot_iters": 55050240,
            "timestamp": null,
            "total_iters": 1181457178939,
            "weight": 16169517125
        },
        "space": 1050872818331879168,
        "sub_slot_iters": 55050240,
        "sync": {
            "sync_mode": false,
            "sync_progress_height": 0,
            "sync_tip_height": 0,
            "synced": true
        }
    },
    "success": true
}
```

