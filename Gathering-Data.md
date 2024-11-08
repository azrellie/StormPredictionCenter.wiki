This API lets you gather data from the NWS and other US meteorology agencies in an easy to use format. Usage is pretty straightforward.

## Example 1: Gathering day 1 convective outlook
```cs
StormPredictionCenter spc = new();
RiskArea[] risks = spc.outlooks.getLatestCategoricalOutlook();
foreach (var risk in risks)
{
    Console.WriteLine(risk.ToString());
}
```
Output:<br>
`>> General Thunderstorms Risk | TSTM | Expires: 11/8/2024 12:00:00 PM, Issued: 11/8/2024 12:38:00 AM, Valid: 11/8/2024 1:00:00 AM`<br>
`>> Marginal Risk | MRGL | Expires: 11/8/2024 12:00:00 PM, Issued: 11/8/2024 12:38:00 AM, Valid: 11/8/2024 1:00:00 AM`<br>
`>> Slight Risk | SLGT | Expires: 11/8/2024 12:00:00 PM, Issued: 11/8/2024 12:38:00 AM, Valid: 11/8/2024 1:00:00 AM`

## Example 2: Getting active severe thunderstorm watches
```cs
StormPredictionCenter spc = new();
StormPredictionCenterWatch[] watches = spc.watches.getActiveSevereThunderstormWatches();
foreach (var item in watches)
{
    Console.WriteLine(item.ToString());
}
```
Output:<br>
`>> Severe Thunderstorm Watch 707`

<h6>this wiki is still work in progress, and more will be added to it soon</h6>