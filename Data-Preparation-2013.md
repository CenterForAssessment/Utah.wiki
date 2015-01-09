### Data Preparation of 2013 CRT Data

In the source code below, the data supplied by the Utah State Office of Education (USOE) is an .Rdata file Utah_Data_LONG.Rdata. Following the
data being read into R, the data is cleaned up variable by variable to ensure that it matches previously established data naming conventions. 

```R
##########################################################
####
#### Code for preparation of Utah LONG data
####
##########################################################

library(SGP)
library(data.table)

### Set working directory

### Read in USOE .Rdata file
load("Utah_Data_LONG.Rdata")

### Final cleaning needed for File Andrew uploaded 7/31/13

## Convert ALL 8th grade math to Pre-Algebra
Utah_Data_LONG <- data.table(Utah_Data_LONG)
Utah_Data_LONG[which(CONTENT_AREA == 'MATHEMATICS' & GRADE == 8), GRADE := 'EOCT']
Utah_Data_LONG[which(CONTENT_AREA == 'MATHEMATICS' & GRADE == 'EOCT'), CONTENT_AREA := 'PRE_ALGEBRA']
table(Utah_Data_LONG$GRADE, Utah_Data_LONG$CONTENT_AREA, Utah_Data_LONG$YEAR, Utah_Data_LONG$VALID_CASE)

##  All 0s appear to be Algebra II scores of 0.  All are INVALID CASES too
Utah_Data_LONG$ACHIEVEMENT_LEVEL <- factor(Utah_Data_LONG$ACHIEVEMENT_LEVEL, levels=0:4, 
	labels=c(NA, "Level 1", "Level 2", "Level 3", "Level 4"), ordered=TRUE)

Utah_Data_LONG$ACHIEVEMENT_LEVEL_FULL <- Utah_Data_LONG$ACHIEVEMENT_LEVEL

levels(Utah_Data_LONG$ACHIEVEMENT_LEVEL) <- c(NA, "BP", "BP", "P", "A")

table(Utah_Data_LONG$ACHIEVEMENT_LEVEL, exclude=NULL)
table(Utah_Data_LONG$ACHIEVEMENT_LEVEL_FULL, exclude=NULL)

###  Clean up the ETHNICITY Lables
levels(Utah_Data_LONG$ETHNICITY) <- c("African American", "African American", "American Indian", "Asian", 
	"White", "Hispanic/Latino", "Hispanic/Latino", "Multiple Races", "Pacific Islander", "Unknown", "White")

###  Save data object.
save(Utah_Data_LONG, file="Utah_Data_LONG-2013_FINAL.Rdata")
```

Note that the naming conventions associated with Utah data provided by USOE perfectly conform to the naming conventions used by the SGP Package. 
Although the [SGP Package](http://www.sgp.io) accommodates different state data naming conventions through the use of a meta-data lookup table embedded 
within the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) Rdata object in the package, this is not necessary for Utah because the 
naming conventions have been established in the original `SQL` data pull from the USOE data warehouse (code and process not described here). The variable 
name lookup table for Utah is shown below with **names.provided** giving the state specific names, **names.sgp** the SGP Package specific names, **names.type** 
giving the type associated with the variable which is used within [`summarizeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) 
to construct group summaries, **names.info** providing meta-data associated with the variable, and **names.output** a Boolean indicator of whether variable 
should be used with [`summarizeSGP`](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R).

|names.provided|names.sgp|names.type|names.info|names.output|
|--------------|---------|----------|----------|------------|
|ID|ID|individual|Unique student identifier||
|LAST_NAME|LAST_NAME|label|Student last name||
|FIRST_NAME|FIRST_NAME|label|Student first name||
|CONTENT_AREA|CONTENT_AREA|content|Content area associated with record||
|YEAR|YEAR|time|Year associated with record||
|GRADE|GRADE|institution_level|Grade/Test level associated with record||
|SCALE_SCORE|SCALE_SCORE|measure|Scale score||
|VALID_CASE|VALID_CASE|individual_inclusion|Valid case indicator||
|TEST_NAME|TEST_NAME|misc|Test name||
|ACHIEVEMENT_LEVEL|ACHIEVEMENT_LEVEL|measure|Achievement level||
|SCHOOL_LEVEL|SCHOOL_LEVEL|institution_type|Elementary/Middle/High School level flag||
|SCHOOL_NAME|SCHOOL_NAME|label|School name||
|SCHOOL_NUMBER|SCHOOL_NUMBER|institution|School number||
|DISTRICT_NAME|DISTRICT_NAME|label|School name||
|DISTRICT_NUMBER|DISTRICT_NUMBER|institution|District number||
|STATE_ENROLLMENT_STATUS|STATE_ENROLLMENT_STATUS|institution_inclusion|State inclusion/accountability indicator||
|DISTRICT_ENROLLMENT_STATUS|DISTRICT_ENROLLMENT_STATUS|institution_inclusion|District inclusion/accountability indicator||
|SCHOOL_ENROLLMENT_STATUS|SCHOOL_ENROLLMENT_STATUS|institution_inclusion|School inclusion/accountability indicator||
|SUBGROUP|SUBGROUP|demographic|Student super subgroup status|TRUE|
|GENDER|GENDER|demographic|Student gender|TRUE|
|ETHNICITY|ETHNICITY|demographic|Student ethnicity|TRUE|
|FRL_STATUS|FRL_STATUS|demographic|Student FRL status|TRUE|
|IEP_STATUS|IEP_STATUS|demographic|Student IEP status|TRUE|
|ELL_STATUS|ELL_STATUS|demographic|Student ELL status|TRUE|
|GT_STATUS|GT_STATUS|demographic|Student Gifted Talented Status|TRUE|
|TEST_MEDIUM|TEST_MEDIUM|misc|Test medium||
|HIGH_NEED_STATUS|HIGH_NEED_STATUS|demographic|High need status flag|TRUE|
