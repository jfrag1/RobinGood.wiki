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
      1: {
        assetId: 1,
        quantity: 3
      },
      2: {
        assetId: 3,
        quantity: 10
      }
    },
    watches: {
      3: {
        assetId: 2
      }
    },
    news: [
      {
        headline: "...",
        source: "NYTimes",
        url: "nytimes.com",
        image: "image_url",
        datetime: "123455"
      }
    ]
  },
  session: {
    currentUser: {
      id: 1,
      username: "jfrag1",
      buyingPower: 1000000,
    }
  },
  errors: {
    session: [
      "Incorrect username or password",
      "Password is too short"
    ],
    purchaseForm: ["You don't have enough buying power for that"]
  }
}
```