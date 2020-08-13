```javascript
{
  entities: {
    assets: {
      1: {
        id: 1,
        tickerSymbol: "AMZN",
        companyName: "Amazon",
        recentPrice: 309400
      },
      2: {
        id: 2,
        tickerSymbol: "AAPL",
        companyName: "Apple",
        recentPrice: 44029
      },
      3: {
        id: 3,
        tickerSymbol: "TWTR",
        companyName: "Twitter",
        recentPrice: 3740
      }
    },
    holdings: {
      [
        {
          assetId: 1,
          quantity: 3
        },
        {
          assetId: 3,
          quantity: 10
        }
      ]
    }
  },
  session: {
    currentUser: {
      id: 1,
      username: "jfrag1",
      buyingPower: 1000000,
      watchedAssetIds: [1, 2]
    }
  },
  errors: {
    login: ["Incorrent username or password"],
    signup: ["Password is too short"],
    purchaseForm: ["You don't have enough buying power for that"]
  }
}
```