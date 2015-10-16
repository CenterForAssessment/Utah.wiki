Data analysis is conducted using the [R Software Environment](http://www.r-project.org/) in conjunction with the [SGP Package](http://www.sgp.io). Broadly, the analysis takes place in 6 steps.

1. [`prepareSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/prepareSGP.R)
2. [`analyzeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/analyzeSGP.R)
3. [`combineSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R)
4. [`summarizeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R)
5. [`visualizeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/visualizeSGP.R)
6. [`outputSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/outputSGP.R)

Because these steps are almost always conducted simultaneously, the [SGP Package](http://www.sgp.io) has wrapper functions 
[`abcSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/abcSGP.R) and 
[`updateSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/updateSGP.R) 
that "wrap" any or all of the above 6 steps into a single function call and simplify the source code associated with the analysis.

For annual state testing systems like Utah, SGP analyses are conducted each year using a similar script. Links to the annual data analysis scripts and accompanying 
documentation are provided as follows:

* [2013 SGP Analysis](https://github.com/CenterForAssessment/Utah/wiki/Data-Analysis-2013)
* [2014 SGP Analysis](https://github.com/CenterForAssessment/Utah/wiki/Data-Analysis-2014)
* [2015 SGP Analysis](https://github.com/CenterForAssessment/Utah/wiki/Data-Analysis-2015)
