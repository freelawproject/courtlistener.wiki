Every now and then, we block somebody we shouldn't, and it can be hard to figure out which of our WAF rules is the problem. 

The way to figure this out is to have them make a GET request that is blocked and that contains a random string. Once that's done, you can do an Athena query like so: 

```
SELECT
  from_unixtime(waf.timestamp / 1000) AS time,
  waf.httprequest.clientip            AS clientip,
  waf.httprequest.requestid           AS requestid,
  waf.action                          AS action,
  waf.terminatingRuleId               AS terminatingRuleId,
  waf.httprequest.uri                 AS uri,
  waf.httprequest.args                AS args
FROM waf_logs waf
WHERE
  -- use raw millis for pushdown
  waf.timestamp >= cast(to_unixtime(now() - interval '1' day) * 1000 AS bigint)

  -- the path you expect WAF to log (no scheme/host)
  AND waf.httprequest.uri = '/api/rest/v4/search/'

  -- match q=... as a real parameter boundary (handles q=...&x=..., etc.)
  AND regexp_like(
        coalesce(waf.httprequest.args, ''),
        '(^|&|\\?)q=3vI49oqJ7sXmVVyzDtmr($|&)'
      )
ORDER BY waf.timestamp DESC
LIMIT 50;
```

That should show results for their query. In this case, it says that it was blocked by `blocked_asn_list2`:

<img width="1070" height="350" alt="image" src="https://github.com/user-attachments/assets/db3e707e-cacc-468d-9628-2e2e5ee9d56d" />
