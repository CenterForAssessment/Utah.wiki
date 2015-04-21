### 2013 SGP Analyses

For the 2013 Utah analyses, Student Growth Percentiles are being calculated for 2011, 2012 and 2013.  The work flow established here includes the following 4 steps:

1. Create annual SGP configurations for EOCT analyses as well as the associated norm group preferences included in `SGPstateData`.
2. Conduct Grade-Level ELA, Math, Science SGP Analyses.
3. Conduct End-of-Course Test (EOCT) SGP Analyses.
4. Export data, and produce summaries and visualizations from the `Utah_SGP` object.


#### 1. Create annual SGP configurations.

Unlike grade-level analyses, EOCT analyses are specialized enough so that it is necessary to explicitly specify the analyses to be performed via a configuration.
The configurations associated with the 2013 annual EOCT SGP analyses are located in the Utah repo folder [SGP_CONFIG](https://github.com/CenterForAssessment/Utah/tree/master/SGP_CONFIG/EOCT/2013). 
The configurations are broken up into two separate R scripts:
[MATHEMATICS.R](https://github.com/CenterForAssessment/Utah/blob/master/SGP_CONFIG/EOCT/2013/MATHEMATICS.R), and
[SCIENCE.R](https://github.com/CenterForAssessment/Utah/blob/master/SGP_CONFIG/EOCT/2013/SCIENCE.R).

Each configuration specifies a set of parameters that defines the norm group of students to be examined.  Every potential norm group is defined by, 
at a minimum, the progressions of content area, academic year and grade-level.  Other parameters may also be defined.  Each configuration used for 
the Utah EOCT analyses contain these five elements:

* **sgp.content.areas:** A progression of values that specifies the content areas to be looked at and their order
* **sgp.panel.years:** The progression of the years associated with the content area progression (`sgp.content.areas`) provided in the configuration, 
potentially allowing for skipped years, block schedules, etc.
* **sgp.grade.sequences:** The grade progression associated with the content area and year progressions provided in the configuration. **'EOCT'** 
stands for 'End Of Course Test'.
* **sgp.exact.grade.progression:** A Boolean argument (set to TRUE) indicating whether to run the EXACT configuration as written (rather than 
taking progressively restricted nested subsets of the configuration if FALSE).
* **sgp.norm.group.preference:** Because a student can potentially be analyzed using more than one configuration, this argument provides a ranking 
specifying which SGP is preferable and will ultimately be the SGP matched with the student in the `combineSGP` step.  *Lower numbers correspond with higher preference.*

Note that `sgp.content.areas`, `sgp.panel.years`, and `sgp.grade.sequences` elements are all character strings, and their values correspond to levels found 
in the `CONTENT_AREA`, `YEAR`, and `GRADE` variables in the `Utah_SGP@Data` slot respectively.  As an example, here is an excerpt from the 
[2013 Algebra II configuration script](https://github.com/CenterForAssessment/Utah/blob/master/SGP_CONFIG/EOCT/2013/MATHEMATICS.R#L281):

```R
### Algebra II

ALGEBRA_II_2013.config <- list(
	# ...
	ALGEBRA_II.2013 = list(
		sgp.content.areas=c(rep('MATHEMATICS', 2), 'PRE_ALGEBRA', 'ALGEBRA_I', 'GEOMETRY', 'ALGEBRA_II'),
		sgp.panel.years=as.character(2008:2013),
		sgp.grade.sequences=list(c(6:7, 'EOCT', 'EOCT', 'EOCT', 'EOCT')),
		sgp.exact.grade.progression=TRUE,
		sgp.norm.group.preference=4),
	ALGEBRA_II.2013 = list(
		sgp.content.areas=c('MATHEMATICS', 'PRE_ALGEBRA', 'ALGEBRA_I', 'GEOMETRY', 'ALGEBRA_II'),
		sgp.panel.years=as.character(2009:2013),
		sgp.grade.sequences=list(c(7, 'EOCT', 'EOCT', 'EOCT', 'EOCT')),
		sgp.exact.grade.progression=TRUE,
		sgp.norm.group.preference=5),

	# ...
)
```

Configurations are R scripts that are sourced as part of the larger SGP analysis to be discussed later. In addition, the `SGPstateData` needs to be updated
with the norm group preference embedded within the configurations. To do this, an Rdata object needs to be constructed and then embedded within `SGPstateData` 
(either manually or included in the package build itself). To create the Rdata object with the norm groups preferences utilize/source the R script 
[configToSGPNormGroup.R](https://github.com/CenterForAssessment/Utah/blob/master/SGP_CONFIG/configToSGPNormGroup.R) in the 
[SGP_CONFIG](https://github.com/CenterForAssessment/Utah/tree/master/SGP_CONFIG) folder as follows:

```R
source("configToSGPNormGroup.R")
```

*Note that this source code file does 
[change annually](https://github.com/CenterForAssessment/Utah/commit/b9e565d51726ef3c397a406de1ed38edf13b1da9#diff-865d913450d4bcfdb38dc94123ec5642L237), 
so it may be necessary to 
[review previous versions](https://github.com/CenterForAssessment/Utah/blob/5a3f0d38553687011ebce0f32b9f68e05ecf1940/SGP_CONFIG/configToSGPNormGroup.R) 
in the future.*

This creates and saves the Rdata object 
[UT_SGP_Norm_Group_Preference.Rdata](https://github.com/CenterForAssessment/Utah/blob/master/SGP_CONFIG/UT_SGP_Norm_Group_Preference.Rdata)
containing the norm group preferences (the `UT_SGP_Norm_Group_Preference` object is just a data.frame/data.table containing information about what the 
rank ordering of the configurations are in terms of preference). 

The `UT_SGP_Norm_Group_Preference` can either be embedded into `SGPstateData` manually or submitted to the 
[SGP Package maintainers](https://github.com/CenterForAssessment/SGP#contributors) for inclusion in the package so that it is contained in `SGPstateData` when the package is loaded.


#### 2. Conduct Grade-Level SGP Analyses.

```R
#############################################################################
#############################################################################
####
####    Create 2011, 2012 & 2013 Grade level SGPs for Utah.
####
#############################################################################
#############################################################################

### Load required libraries
library(SGP)
library(data.table)

### Load Data
load("Utah_Data_LONG.Rdata")

#################################################################
####	prepareSGP: Prepare SGP Object for Analysis
#################################################################

###  :
###

Utah_SGP <- prepareSGP(Utah_Data_LONG)

#################################################################
####	analyzeSGP: Produce cohort percentiles and projections
#################################################################

###
###  Grade level tests as usual with content areas specified:
###

Utah_SGP <- analyzeSGP(Utah_SGP,
						years=c('2011', '2012', '2013'),
						content_areas=c("ELA", "MATHEMATICS", "SCIENCE"),
						grades=3:11,
						sgp.percentiles.baseline=FALSE,
						sgp.projections.baseline= FALSE,
						sgp.projections.lagged.baseline=FALSE,
						simulate.sgps=FALSE,
						parallel.config=list(
							BACKEND="PARALLEL", 
							WORKERS=list(PERCENTILES=22, PROJECTIONS=18, LAGGED_PROJECTIONS=12)))

```


#### 3. Conduct EOCT SGP Analyses.

The EOCT analyses require that we supply the `sgp.config` argument of `analyzeSGP` as a list of desired configurations.  These were written in 
[Step 1.](https://github.com/CenterForAssessment/Utah/wiki/Data-Analysis-2013#1-create-annual-sgp-configurations) and must now be read into `R` 
and concatenated into a master configuration list (called `UT.config` here).

```R

###
###		EOCT custom configuration specified analyses
###

### Load 2011, 2012 & 2013 EOCT Configuration files and create UT.config list argument

source("SGP_CONFIG/EOCT/2011/MATHEMATICS.R")
source("SGP_CONFIG/EOCT/2011/SCIENCE.R")

source("SGP_CONFIG/EOCT/2012/MATHEMATICS.R")
source("SGP_CONFIG/EOCT/2012/SCIENCE.R")

source("SGP_CONFIG/EOCT/2013/MATHEMATICS.R")
source("SGP_CONFIG/EOCT/2013/SCIENCE.R")

UT.config <- c( 
		EARTH_SCIENCE_2011.config, 
		BIOLOGY_2011.config, 
		CHEMISTRY_2011.config, 
		PHYSICS_2011.config,
		PRE_ALGEBRA_2011.config,
		ALGEBRA_I_2011.config, 
		GEOMETRY_2011.config,
		ALGEBRA_II_2011.config,

		EARTH_SCIENCE_2012.config, 
		BIOLOGY_2012.config, 
		CHEMISTRY_2012.config, 
		PHYSICS_2012.config,
		PRE_ALGEBRA_2012.config,
		ALGEBRA_I_2012.config, 
		GEOMETRY_2012.config,
		ALGEBRA_II_2012.config,
				
		EARTH_SCIENCE_2013.config, 
		BIOLOGY_2013.config, 
		CHEMISTRY_2013.config, 
		PHYSICS_2013.config,
		PRE_ALGEBRA_2013.config,
		ALGEBRA_I_2013.config, 
		GEOMETRY_2013.config,
		ALGEBRA_II_2013.config)
		

Utah_SGP <- analyzeSGP(Utah_SGP,
						sgp.config=UT.config,
						sgp.percentiles=TRUE,
						sgp.projections=FALSE,
						sgp.projections.lagged=FALSE,
						sgp.percentiles.baseline=FALSE,
						sgp.projections.baseline= FALSE,
						sgp.projections.lagged.baseline=FALSE,
						simulate.sgps=FALSE,
						parallel.config=list(
							BACKEND="PARALLEL", 
							WORKERS=list(PERCENTILES=14)))

```

#### 4. Export data, and produce summaries and visualizations from the Utah_SGP object.

Finally we will combine the 2011-2013 grade-level and EOCT results into the original longitudinal data in the SGP object using the 
[`combineSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/combineSGP.R) function.  Once the results have been merged in, 
we can produce numerous summary tables and visualizations.  The student-level data is also output as pipe-delimited text files
in both longitudinal and wide formats.

```R
##############################################################
### 		 combineSGP
##############################################################

Utah_SGP <- combineSGP(Utah_SGP) 
						
##############################################################
###  		summarizeSGP  
##############################################################

Utah_SGP <- summarizeSGP(Utah_SGP, 
						parallel.config=list(
							BACKEND="PARALLEL", 
							WORKERS=list(SUMMARY=14)))

save(Utah_SGP, file="Utah_SGP.Rdata")

##############################################################
###  		outputSGP
##############################################################

outputSGP(Utah_SGP, output.type=c("LONG_Data", "WIDE_Data"))

##############################################################
### 		 visualizeSGP
##############################################################

visualizeSGP(Utah_SGP,
	plot.types="studentGrowthPlot",
	sgPlot.demo.report=TRUE,
	sgPlot.produce.plots=TRUE,
	parallel.config=list(
	BACKEND="PARALLEL", 
	WORKERS=list(SG_PLOTS=6)))

visualizeSGP(Utah_SGP,
	plot.types="growthAchievementPlot",
	gaPlot.content_areas=c("ELA", "MATHEMATICS", "SCIENCE"),
	gaPlot.years=c("2011", "2012", "2013"),
	gaPlot.format="presentation",
	parallel.config=list(
		BACKEND="PARALLEL", 
		WORKERS=list(GA_PLOTS=6)))
```

#### [Next Section: 2014 Data Analysis](https://github.com/CenterForAssessment/Utah/wiki/Data-Analysis-2014)