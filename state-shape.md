```javascript
{
  entities: {
    watchedAssets: {
      "AAPL": {
        id: 2,
        tickerSymbol: "AAPL",
        companyName: "Apple",
        recentPrice: 44029,
        percentChange: 1.23,
        holdingId: 3
      }
    },
    ownedAssets: {
      "AMZN": {
        id: 1,
        tickerSymbol: "AMZN",
        companyName: "Amazon",
        recentPrice: 309400,
        percentChange: -2.74,
        holdingId: 1,
        quantity: 3
      },
      "TWTR": {
        id: 3,
        tickerSymbol: "TWTR",
        companyName: "Twitter",
        recentPrice: 3740,
        percentChange: 3.91,
        holdingId: 2,
        quantity: 10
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
      buyingPower: 1000000
    }
  },
  errors: {
    session: [
      "Incorrect username or password",
      "Password is too short"
    ],
    purchase: ["You don't have enough buying power for that"]
  }
}
```