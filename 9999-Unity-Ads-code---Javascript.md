`#pragma strict`
`2	`
`3	import UnityEngine.Advertisements;`
`4	`
`5	function Start () {`
`6	`
`7	Advertisement.Initialize ("1175435");`
`…	`
`14	if(Advertisement.IsReady() && i == 1){ `
`15	Advertisement.Show(); `
`16	i = 0;`
`17	}`
`18	}`
`19	*/`
`20	function ShowMeAnAdPls()`
`21	{`
`22	if(Advertisement.IsReady("video")){ `
`23	Advertisement.Show("video"); `
`24	}`
`25	}`