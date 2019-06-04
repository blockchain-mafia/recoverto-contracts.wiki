# Recover


## owners - view
|name |type |description
|-----|-----|-----------
||address|
**Add Documentation for the method here**

## arbitratorExtraData - view
_No parameters_
**Add Documentation for the method here**

## payArbitrationFeeByFinder - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Pay the arbitration fee to raise a dispute. To be called by the finder. UNTRUSTED. Note that this function mirrors payArbitrationFeeByFinder.

## payArbitrationFeeByOwner - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Pay the arbitration fee to raise a dispute. To be called by the owner. UNTRUSTED. Note that the arbitrator can have createDispute throw, which will make this function throw and therefore lead to a party being timed-out. This is not a vulnerability as the arbitrator can rule in favor of one party anyway.

## isItemExist - view
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
Get the existence of an item.
Return : True if the item exists else false.

## rule - read
|name |type |description
|-----|-----|-----------
|_disputeID|uint256|ID of the dispute in the Arbitrator contract.
|_ruling|uint256|Ruling given by the arbitrator. Note that 0 is reserved for "Not able/wanting to make a decision".
Give a ruling for a dispute. Must be called by the arbitrator. The purpose of this function is to ensure that the address calling it has the right to rule on the contract.

## changeRewardAmount - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
|_rewardAmount|uint256|The amount of the reward for the item.
Change the reward amount of the item.

## items - view
|name |type |description
|-----|-----|-----------
||bytes32|
**Add Documentation for the method here**

## getItemIDsByOwner - view
|name |type |description
|-----|-----|-----------
|_owner|address|The specified address.
Get IDs for items where the specified address is the owner.
Return : itemIDs The items IDs.

## changeAddressAndDescriptionEncrypted - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
|_addressForEncryption|address|Time after which a party can automatically execute the arbitrable transaction.
|_descriptionEncryptedLink|string|The recipient of the transaction.
Change the address used to encrypt the description link and the description.

## getClaimIDsByAddress - view
|name |type |description
|-----|-----|-----------
|_finder|address|The specified address.
Get IDs for claims where the specified address is the finder. Note that the complexity is O(c), where c is amount of claims.
Return : claimIDs The claim IDs.

## arbitrator - view
_No parameters_
**Add Documentation for the method here**

## appeal - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Appeal an appealable ruling. Transfer the funds to the arbitrator. Note that no checks are required as the checks are done by the arbitrator.

## resetClaims - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The ID of the item.
Reset claims for an item.

## acceptClaim - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Accept a claim an item.

## submitEvidence - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
|_evidence|string|A link to an evidence using its URI.
Submit a reference to evidence. EVENT.

## claims - view
|name |type |description
|-----|-----|-----------
||uint256|
**Add Documentation for the method here**

## feeTimeout - view
_No parameters_
**Add Documentation for the method here**

## claim - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
|_finder|address|The address of the finder.
|_descriptionLink|string|The link to the description of the item (optionnal).
Claim an item.

## timeOutByFinder - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Pay finder if owner of the item fails to pay the fee.

## changeTimeoutLocked - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
|_timeoutLocked|uint256|Timeout after which the finder can call the function `executePayment`.
Change the reward amount of the item.

## getClaimsByItemID - view
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
Get claims of an item.
Return : The claim IDs.

## disputeIDtoClaimAcceptedID - view
|name |type |description
|-----|-----|-----------
||uint256|
**Add Documentation for the method here**

## changeDescription - read
|name |type |description
|-----|-----|-----------
|_description|string|The contact information.
Change the general contact fallback information.

## executeTransaction - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Transfer the transaction's amount to the finder if the timeout has passed.

## pay - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
|_amount|uint256|Amount to pay in wei.
Pay finder. To be called if the item has been returned.

## addItem - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|The index of the item.
|_addressForEncryption|address|Link to the meta-evidence.
|_descriptionEncryptedLink|string|Time after which a party can automatically execute the arbitrable transaction.
|_rewardAmount|uint256|The recipient of the transaction.
|_timeoutLocked|uint256|Timeout after which the finder can call the function `executePayment`.
Add item.

## timeOutByOwner - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
Reimburse owner of the item if the finder fails to pay the fee.

## reimburse - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|The index of the claim.
|_amountReimbursed|uint256|Amount to reimburse in wei.
Reimburse owner of the item. To be called if the item can't be fully returned.

## constructor - read
|name |type |description
|-----|-----|-----------
|_arbitrator|address|
|_arbitratorExtraData|bytes|
|_feeTimeout|uint256|
function Object() { [native code] }

## HasToPayFee - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|
|_party|uint8|
**Add Documentation for the method here**

## Fund - read
|name |type |description
|-----|-----|-----------
|_claimID|uint256|
|_party|uint8|
|_amount|uint256|
**Add Documentation for the method here**

## ItemClaimed - read
|name |type |description
|-----|-----|-----------
|_itemID|bytes32|
|_finder|address|
|_claimID|uint256|
**Add Documentation for the method here**

## MetaEvidence - read
|name |type |description
|-----|-----|-----------
|_metaEvidenceID|uint256|
|_evidence|string|
**Add Documentation for the method here**

## Dispute - read
|name |type |description
|-----|-----|-----------
|_arbitrator|address|
|_disputeID|uint256|
|_metaEvidenceID|uint256|
|_evidenceGroupID|uint256|
**Add Documentation for the method here**

## Evidence - read
|name |type |description
|-----|-----|-----------
|_arbitrator|address|
|_evidenceGroupID|uint256|
|_party|address|
|_evidence|string|A link to an evidence using its URI.
Submit a reference to evidence. EVENT.

## Ruling - read
|name |type |description
|-----|-----|-----------
|_arbitrator|address|
|_disputeID|uint256|
|_ruling|uint256|
**Add Documentation for the method here**