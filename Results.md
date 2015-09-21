<table>
<tr><th rowspan="2">Vendor</th><th rowspan="2">Device</th><th colspan="2">Result</th><th colspan="2">Theoretical Peak</th><th colspan="2">% Peak</th></tr>
<tr><th>ECC off</th><th>ECC on</th><th>ECC off</th><th>ECC on^</th><th>ECC off</th><th>ECC on</th></tr>

<tr><td rowspan="7">AMD</td>
<td>FirePro S9150</td><td>273</td><td></td><td>320</td><td>280</td><td>85.3</td><td></td></tr>
<tr><td>FirePro S10000</td><td>206</td><td></td><td>240 (x2)</td><td>210 (x2)</td><td>85.8</td><td></td></tr>
<tr><td>Radeon R9 290X</td><td>273</td><td>-</td><td>320</td><td>-</td><td>85.3</td><td>-</td></tr>
<tr><td>Radeon R9 295X2</td><td>273</td><td>-</td><td>320 (x2)</td><td>-</td><td>85.3</td><td>-</td></tr>
<tr><td>Radeon 7970</td><td>219</td><td>-</td><td>264</td><td>-</td><td>83.0</td><td>-</td></tr>
<tr><td>R9 Fury X</td><td>400</td><td>-</td><td>512</td><td>-</td><td>78.1</td><td>-</td></tr>
<tr><td>A10 7850K Radeon R7 (APU)</td><td>17</td><td>-</td><td>34.1</td><td>-</td><td>50.0</td><td>-</td></tr>

<tr><td rowspan="7">NVIDIA</td>
<td>K20c</td><td>174</td><td>152</td><td>208</td><td>182</td><td>83.7</td><td>83.5</td></tr>
<tr><td>K40c</td><td>221</td><td>192</td><td>288</td><td>252</td><td>76.7</td><td>76.2</td></tr>
<tr><td>K80</td><td>205</td><td>182</td><td>480 (240 x 2)</td><td>420 (210 x 2)</td><td>85.4</td><td>86.7</td></tr>
<tr><td>GTX 580</td><td>176</td><td>-</td><td>192.384</td><td>-</td><td>91.5</td><td>-</td>
<tr><td>GTX 780 Ti</td><td>282</td><td>-</td><td>336.5</td><td>-</td><td>83.8</td><td>-</td>
<tr><td>GTX 980</td><td>172</td><td>-</td><td>224</td><td>-</td><td>76.8</td><td>-</td>
<tr><td>GTX 980 Ti</td><td>269</td><td>-</td><td>336</td><td>-</td><td>80.1</td><td>-</td>
</table>

A more complete set of results (including the Bandwidth for each of the 4 kernels) can be found in `results/opencl-results.csv`

^ Calculated as 87.5% of ECC off