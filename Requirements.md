Although any plan is better than no plan, and a good plan executed now is far better than a perfect plan executed too late, there is an old military proverb that "no plan survives contact with the enemy."  This means that while these requirements have been well thought through and are good, our testing the application out in the real world is certain to mean that we will need to iteratively revise it.  Hence, expect such revisions.  This is very much a work in progress

### Requirements

## Overview

This is software intended to track Congressional debate precedence for speakers.  

From the National Speech and Debate Association (NSDA) Unified Manual, 

"When more than one speaker seeks the floor, the presiding officer must follow the precedence/recency method: 1) First recognize students who have not spoken during the session. 2) Next recognize students who have spoken fewer times. 3) Then recognize students who spoke earlier (least recently)."

The only exception to this rule is when a speaker has authorship privileges and, therefore, may speak out of order.

## Future Requirements

The purpose of noting these future requirements now is to make sure that the architecture doesn't design out the possibility of incorporating these requirements.

	• Drag and drop: HTML 5 supports drag-and-drop capability.  The application may need a future capability to drag and drop names to re-arrange what seats they are in.
	• Undo.  A future capability should be to offer the "undo" last action.  This means the system will need to remember its state and the prior state before the change.
	• ADA considerations (should be done before General Availability (GA) release

## Data

	• Table 1: Sessions
		○ ID - a generated unique ID
		○ DateCreated - date
		○ Name - Name of the session
		○ ColumnCount - Seating layout number of columns
		○ RowCount - Seating layout number of rows
		○ NextSpeechNumber -
		○ NextQuestionNumber -
	• Table 2: SessionCompetitors
		○ ID - a generated unique ID
		○ SessionID - must be a valid value in Sessions.ID
		○ Name - Name of competitor
		○ ColumnNumber
		○ RowNumber 
	• Table 3: SessionPresidingOfficers
		○ ID - a generated unique ID
		○ SessionID - must be a valid value in Sessions.ID
		○ CompetitorID - must b e valid value in Competitors.ID
		○ SpeechNumber - The speech number that was the first in which this PO was in charge of; The first PO would be 1
		○ PrecedenceErrorCount
	• Table 3: SessionSpeechPrecedence should have
		○ ID - a generated unique ID
		○ SessionID - must be a valid value in Sessions.ID
		○ CompetitorID - must be a valid value in Competitors.ID
		○ SpeechNumber - the speech number in the session
		○ OutOfOrder boolean flag - this could be calculated at any time, but seemed easier to mark this as it happens
		○ AffOrNegCode
		○ AuthorshipFlag
		○ POSpeechFlag
	• Table 4: SessionQuestionPrecedence should have
		○ ID - a generated unique ID
		○ SessionID - must be a valid value in Sessions.ID
		○ CompetitorID - must be a valid value in Competitors.ID
		○ QuestionNumber - The question number in the session
		○ OutOfOrder boolean flag - this could be calculated at any time, but seemed easier to mark this as it happens

## Main view

The main view will be organized similar to the following

![Congressional debate seating layout](https://github.com/rosswalk/SC-Precedence/blob/master/CongressLayout.jpg)

Above the top row there should be a row of buttons to take an action.  Actions are:
	• Select PO
	• Select Next Speaker
	• Select Next Questioner

In the default state, there should be a text box in each seat ("rectangle") in which the user can edit the name of the participant.  

In the upper left of the rectangle for each speaker, it should show the number of speeches and the last speech number, below it should show the number of questions and last speech number.  For example, assume a speaker has had 2 speeches and the last speech was the 14th speech given in the session.  Assume the speaker has given 6 questions and the last question was the 18th given.  The upper left corner should say:

S:2(14)
Q:6(18)

All rectangles in the grid should default to a white, but will change colors based upon the state of the application.

## Select PO
 
When this state is selected, a click on a "seat" will make that competitor "PO".  The PO's seat should be highlighted Yellow for the remainder of the time he/she is PO.

In the upper right corner of the seat, there should be a value for which PO he/she was in the session.  For example, if the PO was the second one for the session, the upper right corner of the seat rectangle should look like:
PO:2(0)

The value in the parenthesis will reflect the number of precedence mistakes made by PO

When the PO is select, the value of SpeecNumber in the table should equal the value of the next speech.  For the first PO in the session, that should be "1"

The PO should be immediately given 2 speeches with the value of the speech number equal to the value of the next speech.  This is to award the PO two speeches but ensure his/her recency is as old as the first speaker since taking office

Select Next Speaker (same procedure for select next questioner)

	• Calculates who should have the next speech and fills the seat ("rectangle") with a light green.
		○ Early in the session, there will many people who all are light green due to equal precedence
	• The user interface should have the ability to click once to select (another click to deselect) each seat ("rectangle")
	• Upon clicking a seat (rectangle), the system additionally calculates who should have the next speech among those who are standing and fills the seat with a dark green
		○ Upon selecting another seat it would recalculate who has precedence among those standing
		○ Early in the session, there may be many with equal precedence and they would all be dark green highlighted
	• A left click should select the speaker chosen and the values updated in the database
	• Note in the database if a selection error was made

## View Results

Name	PO?	S1	S2	S2	SN	Q1	Q2	Q3	QN

The PO field should show the number of which PO this was
SN and QN represent the highest number of speeches or questions made by any competitor
The value in the fields for S1..N and Q1..N are the speech and question number given
If a speech or question was made out of order (not including authorship), it should be highlighted in red

## Session Management

	• Upon opening application it should to go the session management screen
	• The session management option should have the follow submenu options
		○ Edit current session
		○ Load previous session
		○ Copy previous session
		○ Create blank session
	• Edit current session
		○ Name of the session is editable
			§ Be sure to truncate any leading and trailing spaces
			§ Do not allow a name that conflicts with a previous name of a session.  Thus, check the name first before allowing a save (convert all to uppercase or lowercase on the save to verify a match).  Provide an error in read next to the field if the name has already been used and do not save.
		○ The columns and rows for the layout is editable
			§ If a column, row is reduced and would delete a competitor, there must be an "are you sure screen" to confirm before you commit the change.  **This requirement may need further refinement**
		○ Upon save changes it returns to the main state of a screen that shows the layout
	• Load previous session
		○ Display a list of the names and dates of previous sessions
		○ Upon select load the session
	• Perhaps NOT: Copy previous session
		○ Text field to create a name for the new session. Do not allow a name that conflicts with a previous name of a session.
		○ A list box that lists the names and dates of all previous sessions
	• Create blank session
		○ Text field to create a name for the new session. Do not allow a name that conflicts with a previous name of a session.
		○ A seating layout section
		○ Number of Columns
		○ Number of Rows