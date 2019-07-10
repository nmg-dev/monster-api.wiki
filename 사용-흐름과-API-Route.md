1. 사용자가 로그인 페이지를 열고 버튼을 클릭한다.
로그인 버튼에 해당하는 로그인 계정이 OAuth2를 통해 DB에 저장된다.
기존에 저장되어 있던 계정이라면 액세스토큰만 업데이트한다.

1. `php app/cli.php <서비스명> access` 명령으로 로그인 계정의 액세스 토큰으로 광고 계정을 가져온다.
동일한 광고 계정이 중복될 수 있기 때문에 이 명령에서는 로그인 계정에 연결되어 있는 광고 계정 ID만을 확인한다.
가져온 광고 계정은 DB에 저장, 이후 ~ insight 명령에서 활용된다.

1. `php app/cli.php <서비스명> insight` 명령으로 광고 계정에 연결된 캠페인, 광고 세트 및 크리에이티브 정보를 가져온다.
가져온 데이터는 이후 API를 통해 서비스한다.

1. GET http://host/<서비스명>/account : 광고 계정 목록을 JSON 형태로 반환한다.

페이로드payload 샘플: /facebook/account
```
{
	"1": {
		"id": "1",
		"service": "facebook",
		"uid": "123456789098765",
		"profile": {
			"id": "act_123456789098765",
			"name": "샘플_계정_NMG",
			...
		}
		"status": "1",
		"created_at": 1562228360,
		"updated_at": 1562229109,
		"visited_at": null,
	}, 
	"2": ...
}
```

5. GET http://host/<서비스명>/account/<id> : id=<id>인 광고 계정의 상세 인사이트 데이터를 반환한다

페이로드payload 샘플: /facebook/account/1
```
{
	"id": "1",
	"service": "facebook",
	"uid": "123456789098765",
	"campaigns": {
		"1": {
			"id": "1",
			"service": "facebook",
			"uid": "1234567890987654321",
			"account_id": "1",
			"status": "0",
			"errors": null,
			"created_at": ...,
			"updated_at": ...,
			"deleted_at": ...,
			"visited_at": ...,
		}, ...
	},
	"adgroups": {
		"1": {
			"id": "1",
			"service": "facebook",
			"uid": "123456789098765432222",
			"account_id": "1",
			"campaign_id": "1",
			"profile": {
				"budget_daily": "0",
				"budget_total": "2000000",
				"targeting": ...,
			}, 
			"status": "0",
			"errors": null,
			"created_at": ...,
			"updated_at": ...,
			"deleted_at": ...,
			"visited_at": ...,
		}, ...
	},
	"ads": {
		"1": {
			"id": "1",
			"service": "facebook",
			"uid": "1234567890987654321333",
			"account_id": "1",
			"campaign_id": "1",
			"group_id": "1",
			"profile": {
				"name": "샘플_캠페인_크리에이티브",
				"bid_amount": ...,
				"creatives": { ... },
			}, 
			"insight": {
				"0": {
					"day_id": "2019-07-10",
					"item_id": "1",
					"impressions": ...,
					"clicks": ...,
					"conversions": ...,
					"spendings": ...,
					"stats": ...,
					...
				},
				"1": ...,
			}, 
			"impressions": ...,
			"clicks": ...,
			"conversions": ...,
			"spendings": ...,
			
			"status": "0",
			"errors": null,
			"created_at": ...,
			"updated_at": ...,
			"deleted_at": ...,
			"visited_at": ...,
		}, ...
	}, 
	"errors": null,
	"created_at": ...,
	"updated_at": ...,
	"deleted_at": null, 
	"visited_at": null,
}
```