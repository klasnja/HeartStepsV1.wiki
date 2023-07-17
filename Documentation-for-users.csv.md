`users.csv` is a 37x120 data frame that contains demographic information on the participants as well as the results of the intake and exit surveys. Participants were interviewed before the study and after completing it. The exit survey re-administers the activity choice index, self-efficacy for physical activity and the [IPAQ](https://github.com/klasnja/HeartStepsV1/blob/main/surveys/IPAQ_English_self-admin_short.pdf). 

The surveys collected data on the following topics:
* Demographic data
* Mobile phone use
* Walking environment at work
* Conscientiousness
* Activity Choice Index (intake and exit)
* Self-Efficacy for Physical Activity (intake and exit)
* International Prevalence Study (IPS) on Physical Activity
* International Physical Activity Questionnaire (IPAQ)(intake and exit)
* **identifier**: user.index

The baseline questionnaire is located [here](https://github.com/klasnja/HeartStepsV1/blob/main/surveys/HeartSteps%20baseline%20questionnaire.pdf).

The references for the validated instruments included in the background questionnaire are as follows:

**Conscientiousness**
The conscientiousness measure is a subset of the 10-item version of the conscientiousness scale in the International Personality Item Pool (IPIP). The full scale can be found here: https://ipip.ori.org/newNEODomainsKey.htm

Scoring: 
- positive items are scored 1 for Very Inaccurate to 5 for Very Accurate. 
- negative items are scored 5 for Very Accurate to 1 for Very Inaccurate.
- items are just added up. So, the score for the HeartSteps measure ranges from 7 to 35.

**Activity Choice Index**
Activity choice index measures someone’s likelihood to engage in incidental physical activity. The description of the scale and the information about scoring and validation are here:

`Mullen, S. P., Silva, M. N., Sardinha, L. B., & Teixeira, P. J. (2016). Initial Validation of the Activity Choice Index Among Overweight Women. Res Q Exerc Sport, 87(2), 174–181. https://doi.org/10.1080/02701367.2016.1152349`

**Self-Efficacy**
The self-efficacy for physical activity scale is the one described here:

`Marcus, B. H., Selby, V. C., Niaura, R. S., & Rossi, J. S. (1992). Self-Efficacy and the Stages of Exercise Behavior Change. Research Quarterly for Exercise and Sport, 63(1), 60–66. https://doi.org/10.1080/02701367.1992.10607557`

Parts of the background questionnaire not listed above were custom measures that we developed. 

[**PANES**](https://github.com/klasnja/HeartStepsV1/blob/main/surveys/PANES_survey.pdf)
`Sallis, J. F., Kerr, J., Carlson, J. A., Norman, G. J., Saelens, B. E., Durant, N., & Ainsworth, B. E. (2010). Evaluating a brief self-report measure of neighborhood environments for physical activity research and surveillance: Physical Activity Neighborhood Environment Scale (PANES). J Phys Act Health, 7(4), 533–540.`

[**IPAQ**](https://github.com/klasnja/HeartStepsV1/blob/main/surveys/IPAQ_English_self-admin_short.pdf)
`Hallal, P. C., & Victora, C. G. (2004). Reliability and validity of the International Physical Activity Questionnaire (IPAQ). Medicine and Science in Sports and Exercise, 36(3), 556.`


Ratings, agreement levels, likelihoods and confidence levels correspond to a 5-point likert scale (1=strongly agree to 5=strongly disagree)


| Intake Survey Columns       | Description                                                                                                                                             | Exit Survey Columns        | Description                                                              |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|--------------------------------------------------------------------------|
| user\.index                 | User ID                                                                                                                                                 |                            |                                                                          |
| intake\.survey\.utime       | Date\-time, when the intake survey was completed                                                                                                        | exit\.survey\.utime        | Date\-time of exit survey appointment (2 NA, can possibly be inferred by any *last.* variable)                                    |
| intake\.survey\.tz          | Intake interview timezone                                                                                                                               | exit\.survey\.tz           | Exit interview timezone is taken to be the last notification timezone    |
| intake\.survey\.gmtoff      | Minutes difference of local timezone to UTC at intake interview time                                                                                    | exit\.survey\.gmtoff       | Minutes difference of local timezone to UTC at exit interview time       |
| first\.ema\.response\.utime | Date\-time, first date of a response to an EMA                                                                                                          | last\.ema\.response\.utime | Date\-time, last date of a response to an EMA                            |
| first\.notif\.utime         | Date\-time, first date of notification \(EMA or walking suggestion\) sent                                                                               | last\.notif\.utime         | Date\-time, last date of notification \(EMA or walking suggestion\) sent |
| first\.steps\.utime         | Date\-time, first recorded steps                                                                                                                        | last\.steps\.utime         | Date\-time, last recorded steps                                          |
| travel\.start               | Date, start date of a user’s vacation during the study that didn’t count into study                                                                     |                            |                                                                          |
| travel\.end                 | Date, end date of a user’s vacation during the study that didn’t count into study                                                                       |                            |                                                                          |
| dropout\.date               | Date, dropout date if the user dropped out of the study, NA if study was completed                                                                      |                            |                                                                          |
| totaldays                   | Total days participated \(period during which steps where tracked or the period till the exit survey, depending on what was shorter\)                   |                            |                                                                          |
| own\.phone                  | Logical, if the user uses their own phone                                                                                                               |                            |                                                                          |
| age                         | Age in years                                                                                                                                            |                            |                                                                          |
| gender                      | Gender: 0=male, 1=female, 2=transgender                                                                                                                 |                            |                                                                          |
| marital                     | Marital status: 1=single, 2=married, 3=divorced/widowed/separated, 4=domestic partnership, 5=other                                                      |                            |                                                                          |
| marother                    | Description of "other" martial status                                                                                                                   |                            |                                                                          |
| ethnicity                   | 1=american indian, 2=asian/pacific islander, 3=black/african american, 4=hispanic/latino, 5=white/caucasian, 6=other                                    |                            |                                                                          |
| ethother                    | Description of "other" ethnicity                                                                                                                        |                            |                                                                          |
| household\.size             | Number of people in the user's household                                                                                                                |                            |                                                                          |
| children                    | Number of children of the user                                                                                                                          |                            |                                                                          |
| childhome                   | Number of children in the user's household                                                                                                              |                            |                                                                          |
| occupation                  | User's job title                                                                                                                                        |                            |                                                                          |
| education                   | Highest level of education completed                                                                                                                    |                            |                                                                          |
| vacation                    | Answer \(0=no, 1=yes, 2=not sure\) to: "Do you anticipate going on vacation or out of town for more than two days at a time during the next six weeks?" |                            |                                                                          |



## Mobile Phone Use
| Intake Survey Columns | Description                                                                                                                                                                             |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| screentime            | Answer \(1=30x/day, 2=10\-30x/day, 3=5\-9x/day, 4=3\-4x/day, 5=1\-2x/day, 6= < 1x/day\) to: "How often do you turn on the screen on your mobile phone on a typical day for any reason?" |
| sms                   | Logical, if the user does SMS messaging with the mobile phone on a typical day                                                                                                          |
| messaging             | Logical, if the user does other messaging with their mobile phone on a typical day                                                                                                      |
| call                  | Logical, if the user does voice calls with their mobile phone on a typical day                                                                                                          |
| email                 | Logical, if the user does email with their mobile phone on a typical day                                                                                                                |
| calendar              | Logical, if the user does calendar with their mobile phone on a typical day                                                                                                             |
| web                   | Logical, if the user does web browsing with their mobile phone on a typical day                                                                                                         |
| social                | Logical, if the user does social media with their mobile phone on a typical day                                                                                                         |
| other\.mobile         | Description of other things the user does with their mobile phone                                                                                                                       |
| fitapp                | Answer \(yes or no\) to: "Do you currently use any health or fitness applications on your mobile phone?"                                                                                |
| fitapp\.names         | Description of fitness applications used                                                                                                                                                |
| fittracker            | Answer \(yes or no\) to: "Have you ever used a physical\-activity tracker such as Nike FuelBand, Fitbit, Jawbone UP, etc\.?"                                                            |
| fittracker\.names     | Description of physical activity tracker used                                                                                                                                           |
| phonecomfort          | Rating: comfort using their mobile phone                                                                                                                                                |
| compcomfort           | Rating: comfort using computers in general                                                                                                                                              |


## Walking environment at work
| Intake Survey Columns | Description                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------|
| office\.shops         | Agreement: "There are shops and restaurants in easy walking distance \(10\-15 min\) from my office" |
| office\.pleasant      | Agreement: "The area close to my office is pleasant to walk around"                                 |
| office\.sidewalk      | Agreement: "There are sidewalk on most of the streets around my office"                             |


## Conscientiousness
| Intake Survey Columns | Description                                          |
|-----------------------|------------------------------------------------------|
| consc\.detail         | Agreement: "I pay attention to details"              |
| consc\.prepared       | Agreement: "I am always prepared"                    |
| consc\.carryplans     | Agreement: "I carry out plans"                       |
| consc\.startwork      | Agreement: "I find it difficult to get down to work" |
| consc\.wastetime      | Agreement: "I waste my time"                         |
| consc\.duties         | Agreement: "I shirk my duties"                       |
| consc\.makeplans      | Agreement: "I make plans and stick to them"          |
| consc                 | Summary measure of conscientiousness                 |

## Activity Choice Index
| Intake Survey Columns | Description                                                                            | Exit Survey Columns | Description                                                                          |
|-----------------------|----------------------------------------------------------------------------------------|---------------------|--------------------------------------------------------------------------------------|
| stairs\.intake        | Likelihood: "Use the stairs instead of the escalator or elevator” during intake survey | stairs\.exit        | Likelihood: "Use the stairs instead of the escalator or elevator” during exit survey |
| walk\.intake          | Likelihood: "Walk instead of using transportation” during intake survey                | walk\.exit          | Likelihood: "Walk instead of using transportation” during exit survey                |
| parkfar\.intake       | Likelihood: "Park away from my destination” during intake survey                       | parkfar\.exit       | Likelihood: "Park away from my destination” during exit survey                       |
| workoutbreaks\.intake | Likelihood: "Use work breaks to be physically active” during intake survey             | workoutbreaks\.exit | Likelihood: "Use work breaks to be physically active” during exit survey             |
| stand\.intake         | Likelihood: "stand up instead of sitting” during intake survey                         | stand\.exit         | Likelihood: "stand up instead of sitting” during exit survey                         |


## Self-efficacy for physical activity
| Intake Survey Columns    | Description                                                                                                | Exit Survey Columns    | Description                                                                                              |
|--------------------------|------------------------------------------------------------------------------------------------------------|------------------------|----------------------------------------------------------------------------------------------------------|
| selfeff\.tired\.intake   | Confidence in participating in physical activity when: "I am tired” during intake survey                   | selfeff\.tired\.exit   | Confidence in participating in physical activity when: "I am tired” during exit survey                   |
| selfeff\.badmood\.intake | Confidence in participating in physical activity when: "I am in a bad mood” during intake survey           | selfeff\.badmood\.exit | Confidence in participating in physical activity when: "I am in a bad mood” during exit survey           |
| selfeff\.notime\.intake  | Confidence in participating in physical activity when: "I feel I don't have the time” during intake survey | selfeff\.notime\.exit  | Confidence in participating in physical activity when: "I feel I don't have the time” during exit survey |
| selfeff\.vaca\.intake    | Confidence in participating in physical activity when: "I am on vacation” during intake survey             | selfeff\.vaca\.exit    | Confidence in participating in physical activity when: "I am on vacation” during exit survey             |
| selfeff\.precip\.intake  | Confidence in participating in physical activity when: "It is raining or snowing” during intake survey     | selfeff\.precip\.exit  | Confidence in participating in physical activity when: "It is raining or snowing” during exit survey     |
| selfeff\.intake          | Summary measure for self\-efficacy during intake survey                                                    | selfeff\.exit          | Summary measure for self\-efficacy during exit survey                                                    |


## International Prevalence Study (IPS) on Physical Activity
| Intake Survey Columns | Description                                                                                                                                                                                                                                                                                                                                         |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| house                 | Answer \(1=detached single\-family, 2=townhouses/apartments/condos, 3=mix of single family residences and townhouses/apartments/condos, 4=apartments/condos of 4\-12 stories, 5=apartments/condos of >12 stories, 77=don't know/not sure                                                                                                            |
| shopshome             | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "Many shops, stores, markets, and other places to buy things are within easy walking distance of my home"                                                                                                                       |
| transithome           | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "It is within a 10\-15 minutes walk to a transit stop \(such as bus, train, trolley, or tram\) from my home\. Would you say that you\.\.\."                                                                                     |
| sidewalkhome          | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure, 88=does not apply to my neighborhood\) to: "There are sidewalks on most of the streets in my neighborhood\. Would you say that you\.\.\."                                                                                            |
| canbike               | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure, 88=does not apply to my neighborhood\) to: "There are facilities to bicycle in or near my neighborhood, such as special lanes, separate paths or trails, shared use paths for cycles and pedestrians\. Would you say that you\.\.\." |
| recfacilities         | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "My neighborhood has several free or low cost recreation facilities, such as parks, walking trails, bike paths, recreation centers, playgrounds, public swimming pools, etc\. Would you say that you\.\.\."                     |
| unsafenight           | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "The crime rate in my neighborhood makes it unsafe to go on walks at night\. Would you say that you\.\.\."                                                                                                                      |
| trafficwalk           | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "There is so much traffic on the streets that it makes it difficult or unpleasant to walk in my neighborhood\. Would you say that you\.\.\."                                                                                    |
| seeactive             | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "I see many people being physically active in my neighborhood doing things like walking, jogging, cycling, or playing sports and active games\. Would you say that you\.\.\."                                                   |
| interest              | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "There are many interesting things to look at while walking in my neighborhood\. Would you say you\.\.\."                                                                                                                       |
| motor                 | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "How many motor vehicles in working order \(e\.g\., cars, trucks, motorcycles\) are there at your household?"                                                                                                                   |
| intersections         | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "There are many four\-way intersections in my neighborhood\. Would you say that you\.\.\."                                                                                                                                      |
| sidewalkgood          | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "The sidewalks in my neighborhood are well maintained \(paved, with few cracks\) and not obstructed\. Would you say that you\.\.\."                                                                                             |
| bikegood              | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "Places for bicycling \(such as bike paths\) in and around my neighborhood are well maintained and not obstructed\. Would you say that you\.\.\."                                                                               |
| trafficbike           | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "There is so much traffic on the streets that it makes it difficult or unpleasant to ride a bicycle in my neighborhood\. Would you say that you\.\.\."                                                                          |
| unsafeday             | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "The crime rate in my neighborhood makes it unsafe to go on walks during the day\. Would you say that you\.\.\."                                                                                                                |
| placeshome            | Answer \(1=strongly disagree, 2=somewhat disagree, 3=somewhat agree, 4=strongly agree, 77=don't know/not sure\) to: "There are many places to go within easy walking distance of my home\. Would you say that you\.\.\."                                                                                                                            |


## International Physical Activity Questionnaire (IPAQ)
| Intake Survey Columns | Description                                                                                                                                                                                                            | Exit Survey Columns | Description                                                                                                                                                                                                          |
|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| vigact\.days\.intake  | Answer to: "During the last 7 days, on how many days did you do vigorous physical activities like heavy lifting, digging, aerobics, or fast bicycling?” during intake survey                                           | vigact\.days\.exit  | Answer to: "During the last 7 days, on how many days did you do vigorous physical activities like heavy lifting, digging, aerobics, or fast bicycling?” during exit survey                                           |
| modact\.days\.intake  | Answer to: "During the last 7 days, on how many days did you do moderate physical activities like carrying light loads, bicycling at a regular pace, or doubles tennis? Do not include walking\.” during intake survey | modact\.days\.exit  | Answer to: "During the last 7 days, on how many days did you do moderate physical activities like carrying light loads, bicycling at a regular pace, or doubles tennis? Do not include walking\.” during exit survey |
| walk10\.days\.intake  | Answer to: "During the last 7 days, on how many days did you walk for at least 10 minutes at a time?” during intake survey                                                                                             | walk10\.days\.exit  | Answer to: "During the last 7 days, on how many days did you walk for at least 10 minutes at a time?” during exit survey                                                                                             |
| sit\.time\.intake     | Answer \(number of minutes or NA=don't know/not sure\) to: "During the last 7 days, how much time did you spend sitting on a week day?” during intake survey                                                           | sit\.time\.exit     | Answer \(number of minutes or NA=don't know/not sure\) to: "During the last 7 days, how much time did you spend sitting on a week day?” during exit survey                                                           |


## IPAQ Summary Measures (according to https://sites.google.com/site/theipaq/scoring-protocol)
| Intake Survey Columns   | Description                                                                                                                                                                    | Exit Survey Columns   | Description                                                                                                                                                                  |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| vigact\.time\.intake    | Answer \(number of minutes or NA=don't know/not sure\) to: "How much time did you usually spend doing vigorous physical activities on one of those days?” during intake survey | vigact\.time\.exit    | Answer \(number of minutes or NA=don't know/not sure\) to: "How much time did you usually spend doing vigorous physical activities on one of those days?” during exit survey |
| modact\.time\.intake    | Answer \(number of minutes or NA=don't know/not sure\) "How much time did you usually spend doing moderate physical activities on one of those days?” during intake survey     | modact\.time\.exit    | Answer \(number of minutes or NA=don't know/not sure\) "How much time did you usually spend doing moderate physical activities on one of those days?” during exit survey     |
| walk\.time\.intake      | Answer \(number of minutes or NA=don't know/not sure\) to: "How much time did you usually spend walking on one of those days?” during intake survey                            | walk\.time\.exit      | Answer \(number of minutes or NA=don't know/not sure\) to: "How much time did you usually spend walking on one of those days?” during exit survey                            |
| vigact\.metmins\.intake | MET min of vigorous activity \(vigorous activity min \* days\* 8\) during intake survey                                                                                        | vigact\.metmins\.exit | MET min of vigorous activity \(vigorous activity min \* days\* 8\) during exit survey                                                                                        |
| modact\.metmins\.intake | MET min of moderate activity \(moderate activity min \* days \* 4\) during intake survey                                                                                       | modact\.metmins\.exit | MET min of moderate activity \(moderate activity min \* days \* 4\) during exit survey                                                                                       |
| walk\.metmins\.intake   | MET min of walking activity \(walking activity min \* days \* 3\.3\) during intake survey                                                                                      | walk\.metmins\.exit   | MET min of walking activity \(walking activity min \* days \* 3\.3\) during exit survey                                                                                      |
| metmins\.intake         | Sum of all MET mins during intake survey                                                                                                                                       | metmins\.exit         | Sum of all MET mins during exit survey                                                                                                                                       |
| ipaq\.hepa\.intake      | Calculated categorical score of physical activity, 1 = Low, 2 = Moderate, 3 = High during intake survey                                                                        | ipaq\.hepa\.exit      | Calculated categorical score of physical activity, 1 = Low, 2 = Moderate, 3 = High during exit survey                                                                        |
