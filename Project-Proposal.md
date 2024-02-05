# Team Members

<table>
<tr>
<td>

**Mat. number**
</td>
<td>

**Name**
</td>
<td>

**E-Mail**
</td>
<td>

**Role**
</td>
</tr>
<tr>
<td>11907556</td>
<td>Watzinger Sebastian</td>
<td>e11907556@student.tuwien.ac.at</td>
<td>Security</td>
</tr>
<tr>
<td>11775803</td>
<td>Ferch Bastian</td>
<td>bastian.ferch@tuwien.ac.at</td>
<td>Team-Coordinator</td>
</tr>
<tr>
<td>11808253</td>
<td>Drucker Florian</td>
<td>e11808253@student.tuwien.ac.at</td>
<td>Vice Technical Architect</td>
</tr>
<tr>
<td>11907549</td>
<td>Stöger Stephan</td>
<td>e11907549@student.tuwien.ac.at</td>
<td>Test-Manager</td>
</tr>
<tr>
<td>11809940</td>
<td>Winkler Michael</td>
<td>e11809940@student.tuwien.ac.at</td>
<td>Vice Team- Coordinator</td>
</tr>
<tr>
<td>11815125</td>
<td>Strasser Michael</td>
<td>e11815125@student.tuwien.ac.at</td>
<td>Vice Test-Manager</td>
</tr>
<tr>
<td>01641210</td>
<td>Dmytro Kondrashov</td>
<td>e1641210@student.tuwien.ac.at</td>
<td>Technical Architect</td>
</tr>
</table>


# Project description

Our project is aimed for athletes, who have limited time for training and want a trainer, which should observe them during the training. The optimal time planning is often very essential in training and therefore needs to be planned. 

This system will enable the possibility for the optimal training surroundings and progress beneath their other priorities in life. We want to achieve that, by creating a weekly training plan, which adapts to athletes and trainer time constraints. Furthermore our software will include various tools to analyze the athletes progress. All of the features should work automatically, but this could be constrained to some APIs, where the optional case would be access to the Garmin Connect APIs. Other possibilities would be the Strava API, which has less data, but it is also possible to synchronize automatically. The last option, which is always possible, is the usage of .iFit files, which have to be imported manually.

There are already some tools which analyze fitness progress, but none is focusing on the athlete's possible timeframes for training as we do. 

If access to (some of) these systems is available to us, we will try to add an integration for it as well (for example Garmin API). This will increase usability and user-experience as manual imports will not be required. Regardless, our system shall be designed in a way, such that one only needs to write a new connector for the new API/datasource, requiring minimal effort to seamlessly integrate a new system into ours.

# Features

<table>
<tr>
<th>

**Feature**
</th>
<th>

**Description**
</th>
<th>

**Priority**
</th>
<th>

**Effort**
</th>
</tr>
<tr>
<td>

Time constraint Trainer Athlete (CSP)
</td>
<td>

Trainers should attend most of the training sessions for each athlete. Therefore we implement a CSP algorithm to fit all requirements, if possible.<br>Requirements include timeframes trainers and athletes are available and which parts of the training require the presence of the trainer.
</td>
<td>H</td>
<td>

</td>
</tr>
<tr>
<td>Proposals for changing constraints when CSP is not solvable</td>
<td>If there is no solution for the training plan that satisfies all requirements, the program should propose a minimal set of changes to the requirements so the problem is solvable. Example: Propose to ask certain athletes if they are available at other times.</td>
<td>M</td>
<td>

</td>
</tr>
<tr>
<td>Minimal shift of training times when new Athlete joins</td>
<td>When a new athlete joins the team, the training plan should be newly calculated. This should be done in a manner that disturbs the already fixed time slots of other athletes in a minimal way.</td>
<td>L</td>
<td>

</td>
</tr>
<tr>
<td>Support training groups in CSP</td>
<td>Certain athletes may need to train in a group. This should be considered by the training planner.</td>
<td>L</td>
<td>

</td>
</tr>
<tr>
<td>Display activity</td>
<td>Data for each activity should be displayed in multiple ways. This includes tables (e.g. time for each round of a run), graphs (e.g. heart rate over time) and maps (e.g. route of a run).</td>
<td>H</td>
<td>

</td>
</tr>
<tr>
<td>Create training as trainer</td>
<td>A trainer should be able to create training sessions with given requirements(e.g. distance and speed)</td>
<td>H</td>
<td>

</td>
</tr>
<tr>
<td>

Do training as athlete (and check as marked on calendar)
</td>
<td>A training, created by the trainer, should be able to be done. After importing it, the training should be automatically checked as done. Depending on the accuracy of the goals, the color should differ. </td>
<td>H</td>
<td>

</td>
</tr>
</table>


| **Feature** | **Description** | **Priority** | **Effort** |
|-------------|-----------------|--------------|------------|
| create events and calculate finishing time (based on previous data) | Different events should be created and the finishing time should be calculated based on the previous training sessions. | M |  |
| Calculate fitness of athlete | Based on multiple training and health data, the fitness should be calculated. Other health values can be calculated if any formula is found during the process. | M |  |
| Rate trainings as athlete and trainer | A training should be rated as a athlete and the trainer should rate the performance of the athlete | L |  |
| Import training data | Initially training data should be imported with .iFit and .tcd/.tcx files. If Garmin API is accessible, we prefer to use this method. The fallback API is Strava API, which sends less data and no health data. The health data can be manually imported otherwise. | H |  |
| Compare your fitness to others in the application | All data should be anonymously compared to the current athlete and you can see your ranking. | L |  |

# Domain Model

![](https://lh7-us.googleusercontent.com/PEm2BgqWxu4KW44gqOuzCqlnqlefmBBgnMNuwNslrGOf0dR6HUXvzXn7ycpgDbpt-ehJ4k3-21CHfIXVG_wd4SqjoI5zELTyGexV41f_oaEop0RcoK_vlaeQjIltkHvIDI6XO7eYs8GjfGwMNBFlhJ8){width="764.7357723577236" height="471.40962486949155"}

# Architecture

![](https://lh7-us.googleusercontent.com/lMIBHAFhvOwsnA1CUSJ1I-r0l_ymYK5zcRrzC8p-U5o5HXr4qATNtW7LArTvSEzCOQk0p2Ma7zW7ZkhLaOkQ4De0-DJv-negCruJ3n4UMzP3uh0jkDB8XItZqAu3nxykvX5E4LjhsDIFBrIQzZv3MIY){width="602" height="388"}

Frontend: Angular 17

Backend: Kotlin Spring 6.0.3

DB: PostgreSQL 16.0, MongoDB

Kubernetes (from ASE)

GitLab (from ASE)

# 

# Already existing and similar products

* Do any similar products exist?

Yes, there are multiple products which implement some of our features. Garmin Connect, Strava and TrainingPeaks are some of our similar products. These are the most common ones, but there are many other smaller products.

* What are the reasons for the redevelopment in comparison to using the existing product?

Implement features to help trainers and athletes to plan training sessions together.

# Stakeholder

<table>
<tr>
<td>

**Stakeholder**
</td>
<td>

**Roles & Responsibilities**
</td>
</tr>
<tr>
<td>Athletes</td>
<td>Want to get their training efforts visualized and evaluated. Want help planning training times when their trainers are available. Want to be able to plan events and calculate their finishing times.</td>
</tr>
<tr>
<td>Trainer</td>
<td>Want to be able to plan training for their athletes. Want help planning training together with their athletes.</td>
</tr>
<tr>
<td>Developers</td>
<td>Wants to connect trainers and athletes as well as help athletes maximize their potential using visualizations of their health- and workout-related information.</td>
</tr>
<tr>
<td>Project manager</td>
<td>Wants to equally spread the workload of the project across all team members and enable the team to communicate and work together efficiently. Furthermore, PM aims to ensure that the project is thoroughly planned through, ensuring timely completion of features to be able to present deliverables on-time.</td>
</tr>
</table>


# Legal environment

* Handling of health data needs special consideration according to GDPR
  * Need lawful basis for processing health data (informed consent)
  * stricter safeguards
  * only collect and process health data that is strictly necessary for the intended purpose
* What legal environments apply for your product? 
  * Closed Source

# Cost estimation (working hours per person)

<table>
<tr>
<td>Features</td>
<td>70h</td>
</tr>
<tr>
<td>Kickoff</td>
<td>1h</td>
</tr>
<tr>
<td>Familiarization with new technologies </td>
<td>5h</td>
</tr>
<tr>
<td>Quality Assurance, Testing, Documentation </td>
<td>24h </td>
</tr>
<tr>
<td>Management Reviews (Preparation + Meeting) </td>
<td>6h </td>
</tr>
<tr>
<td>Jour-Fixe </td>
<td>12h</td>
</tr>
<tr>
<td>Internal Meetings, Project Management </td>
<td>32h </td>
</tr>
<tr>
<td>Sum</td>
<td>150h</td>
</tr>
</table>

# 

# 

# Risks

<table>
<tr>
<th>

**Risk**
</th>
<th>

**Probability**
</th>
<th>

**Impact**
</th>
<th>

**Countermeasure**
</th>
</tr>
<tr>
<td>Team member drops out</td>
<td>Low</td>
<td>Duties of member has to be distributed among otder members. Critical role might be vacant.</td>
<td>

Vice role takes over.

Scope of tde project might get reduced, based on tde time of tde dropout.
</td>
</tr>
<tr>
<td>Training API not available</td>
<td>Medium</td>
<td>Healtd-/Workout-data can only be imported manually using iFit-files, severely impacting tde user-experience of tde application.</td>
<td>

Ensure to stay witdin API’s (rate-)limits.

If problems are discovered, tdink about caching options to reduce API-calls appropriately.
</td>
</tr>
<tr>
<td>Computed healtd/time predictions are not accurate</td>
<td>Medium</td>
<td>Key feature of tde application would be broken. Atdletes cannot draw useful conclusions from computed values.</td>
<td>Research otder algoritdms tdat compute tde desired predictions, re-implement algoritdms.</td>
</tr>
<tr>
<td>No useful visualizations are achieved</td>
<td>Low</td>
<td>Trainers and Atdletes cannot draw good conclusions from workout data</td>
<td>Research visualizations of similar applications, re-implement visualizations.</td>
</tr>
<tr>
<td>Unfinished code is pushed to main branch</td>
<td>Low</td>
<td>Failing tests, failing application</td>
<td>Deploy fixes, undo commit, ensure push to main-branch witdout PR is not possible.</td>
</tr>
</table>

