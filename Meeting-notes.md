# Zoom meeting - 10/7/2020 9am

90 min meeting attended by myself and Eric.

* Eric brought up possible requirement of someone needing to complete a survey on someone else's behalf.
* Eric brought up possible requirement of admin being able to make changes to someone else's survey.
* Eric brought up probable requirement of being able to tie questions together for aggregate purposes.  For example, if a question gets reworded with the exact same meaning, different punctuation, etc, need a way to indicate they should be treated as the same question in aggregated reporting.
* We discussed how a COMET admin would indicate that a survey is required for a given clerkship, and how they would get a list of surveys to choose from at that point.  We realized that that person would not necessarily have designer rights in SurveyStore, so we will need some kind of read only role that allows them to query for a list of surveys that they can't necessarily access in SurveyStore.

# Clinical Experiences Committee Zoom meeting - 9/3/2020 7am

Attended by myself, Eric and many others from the CEC group.

Donna presented ppt and brought up question of what level of mobile support should be supported.  It was more of a "think about this and we'll decide later" discussion than anything that was useful for our purposes.

# Zoom meeting - 9/3/2020 10am

Attended by myself, Dan, Eric, Susan, Pat, Donna.  I had to drop out about 40 mins.

Purpose of meeting was *"Exchange of information and develop project plans including a rough timeline."*

* Susan went through the latest draft of the core Clinical Assessment Form
* I demoed the 23andMe survey approach and they seemed receptive.
  * Some concern about the auto-advance.  Stressed that ability to review their answers before submitting is important.  May need to leave them on question until they click a "next" button of some sort.
  * I think it was Donna that suggested questions would not drop of until a section has been completed.
* Pat likes the idea of badges or some kind of achievement system, but the others didn't seem to care about that.
* The idea of an "item bank" was brought up but not discussed in depth while I was on the Zoom
  * Seemed like this is a list that only certain roles can add questions to, and then only those questions can be used to build a survey
* Sounds like they definitely want to incorporate some kind of scoring algorithm, but that will come later.
* Susan provided a *Stages/tasks in Developing the Clinical Assessment form* document

My design thoughts, post meeting:

* My Evals 
  * DataTable of completed surveys
  * New eval
    * Rater chooses clerkship, then student, then survey  
      -or-  
      Rater chooses student, and the clerkship is inferred?
  * What are rules for editing saved evals?
* Admin
  * Survey history/review
  * Item bank
    * Question builder with live preview
  * Survey builder
  * Notification scheduling
  * Reports
  * Users/Roles
  

# Zoom meeting - 7/10/2020 10am

Attended by myself, Dan, Eric, Chris O, Susan, Pat, Donna

Purpose of meeting was to investigate possibility of rewriting the student evaluation feature of Chris C's ClerkshipEvaluations app.

* In this first stage, the goal is to implement support for the expected 7-9 core clerkships.
* They think of the evaluation forms as a single form but with sections of questions that will vary across clerkships.
* They mentioned something about "rubric" and "anchor" questions.
* They would like to see support for conditional branching and aren't sure if the current app supports this.
* Pain points
  * Process of getting forms/questions approved and added is very slow.  The adding part currently has to be done by Chris C.  Dan mentioned that there could be 80 versions of a given form, and if a question is added Chris has to add it for each of the 80 versions.
  * When reviewing completed forms, there is sometimes a lot of superfluous info.  For example, it might display all possible options instead of just the one selected.
  * Duplicate versions of same question.  E.g., same question might be included once with a period and once without.
* Likes
  * An image of the student is displayed so user knows who they are evaluating
  * Fields are auto-populated where appropriate
  * Standardization across forms
* Wants
  * Would like ability to add/edit questions.  Only certain roles would be able to do this.
  * When adding questions, they would like a way to see existing questions that potentially match the question they are trying to add.  The goal is to avoid the duplication mentioned in the Pain Points above.

#### Other considerations

* There are currently issues with Des Moines faculty being able to log on?  Not sure on the specifics.
* Susan mentioned that "it's hard to get good comments from faculty".  Not sure what we would be able to do for that.
* They are interested in adding a scoring component.  Not sure how that would work.
* They mentioned the concept of pre-approved questions.  I think that means a user would be allowed to add these to a form whereas they might not be allowed to with a non-approved one.