### Publisher Registration

* Register Publisher:
<pre>
{
	"publisher-data": {
		"alexandria-publisher": {
			"name": "$PublisherName",
			"address": "$PublisherAddress",
			"timestamp": $UnixTime,
			"emailmd5": "$md5HashOfEmail",
			"bitmessage": "$bitmessageAddress",
			"verifiedPublisher": "$URLofVerificationMessage"
			},
		"signature": "$RegisterPublisherSignature"
		},
	"txid": "$TXID",
	"block": $Block
}
</pre>

### Artifact Messages

* Publish:
<pre>
{
	"oip-041":{
		"artifact":{
			"publisher": "$PublisherAddress",
			"timestamp": 1234567890,
			"type": "$type",
			"info":{
				"title": "$ArtifactTitle",
				"description": "$ArtifactDescription",
				"year": $Year,
				"extraInfo":{
					"artist": "$Artist",
					"company": "$Company",
					"tags":[
						"$artifactTag1",
						"$artifactTag2"
						]
					}
				},
			"payment":{
				"fiat": "$fiatID",
				"scale": 1000:1,
				"sugTip":[
					$sugTipValue1,
					$sugTipValue2,
					$sugTipValue3,
					],
				"tokens": {
					"btc":"$BitcoinAddress"
					}
				},
			"storage":{
				"network": "IPFS",
				"location": "$IPFSAddress,
				"files":[
					{
					"disallowBuy": boolean,
					"dname": "$DisplayName",
					"duration": $DurationInt,
					"fname": "$FileName",
					"fsize": $fileSizeInBytes,
					"minPlay": "$minPlayPriceUSD",
					"sugPlay": "$suggestedPlayPriceUSD",
					"minBuy": "$minBuyyPriceUSD",
					"sugBuy": "$suggestedBuyPriceUSD",
					"promo": "$CutForPromoterSales",
					"retail": "$CutForPlatformSales",
					"ptpFT": $pinToPlayFreeThreshold,
					"ptpDT": $pinToPlayDiscountThreshold,
					"ptpDA": $pinToPlayDiscountAmount,
					"type": "$MediaType",
					"tokenlyID": "$SongTokenlyID"
					},
        		},
        "signature": "$IPFSAddress-$PublisherAddress-$timestamp"
	}
}
</pre>

* Edit:
<pre>
{
	"oip-041":{
		"editArtifact":{
			"txid":"$artifactID",
			"timestamp":1234567890,
			"patch":{
				"add":[
					{
					"path":"/payment/tokens/mtcproducer",
					"value":""
					}
				],
				"replace":[
					{
					"path":"/storage/files/3/fname",
					"value":"birthdayepFirst.jpg"
					},
					{
					"path":"/storage/files/3/dname",
					"value":"Cover Art 2"
					},
					{
					"path":"/info/title",
					"value":"Happy Birthday"
					},
					{
					"path":"/timestamp",
					"value":1481420001
					}
				],
				"remove":[
					{
					"path":"/payment/tokens/mtmproducer"
					},
					{
					"path":"/storage/files/0/sugBuy"
					}
				]
			}
		}
	},
	"signature":"$txid-$MD5HashOfPatch-$timestamp"
}
</pre>
* Transfer:
<pre>
{
	"oip-041":{
		"transferArtifact":{
			"txid":"$artifactID",
			"to":"$newPublisherAddress",
			"from":"$oldPublisherAddress",
			"timestamp":1234567890
		},
	"signature":"$artifactID-$newPublisherAddress-$oldPublisherAddress-$timestamp"
	}
}
</pre>
* Deactivate:
<pre>
{
	"oip-041":{
		"deactivateArtifact":{
			"txid":"$artifactID",
			"timestamp":1234567890
		},
	"signature":"$txid-$publisher-$timestamp"
	}
}
</pre>