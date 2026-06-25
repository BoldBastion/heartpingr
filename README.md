[Heartpingr](https://apify.com/maplerope44/heartpingr?fpr=data)

# Overview

The Heartpingr API allows you to POST a heartbeat and retrieve real-time usage metrics for that event identifier. You can also post sum and meta metrics with each event to aggregate usage over time.
For example, you can send a sum attribute of "token_usage", specifying your AI integration token usage to see the hourly, daily, monthly, and yearly usage at that moment. This can act as a "kill switch" within your
API to restrict usage beyond a certain threshold, so you're never surprised by an overage bill again.

# Key Features

- Real-Time Data: Heartbeats are aggregated in real time.
- Short Circuiting: Add your own custom logic based on the usage results to save yourself.
- Simply POST to the endpoint and start tracking.

# Full Features

For the full experience, with a dashboard and alerts, please visit our official site at [https://heartpingr.maplerope.com](https://heartpingr.maplerope.com).

# Output Schema

Below is a sample output schema provided.

```
{
	"hour": 0,
	"day": 0,
	"month": 0,
	"year": 0,
	"sum": {
		"your_attribute": {
			"hour": 0,
			"day": 0,
			"month": 0,
			"year": 0
		}
	}
}
```

# Support

For issues or assistance, contact support via RapidAPI or email [**heartpingrhelp@maplerope.com**](mailto:heartpingrhelp@maplerope.com).