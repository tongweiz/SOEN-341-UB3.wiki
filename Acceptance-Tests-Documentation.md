This document will outline which tests are testing which user stories.

### Issue #2: As a user or a guest, I want to see a home page.
* This issue was to implement all the different user interface objects on the home page. Their existence 
is tested through their use in the tests for issues #6, #11 and #28.

### Issue #3: As a user or a guest, I want to see the details of a question and its replies.
* This issue was to implement all the different user interface objects in the question page. Their existence
is tested through their use in the tests for issue #16.

### Issue #4: As a user, I want to be able to fill out the information of a new question.
* This issue was to implement the different user interface objects needed to add a new question. Their existence
is tested through their use in the tests for issue #19.

### Issue #6: As a guest, I want to be able to login or register to the system.
* AuthTest::testRegistrationSuccess()
* AuthTest::testRegistrationFailureEmptyName()
* AuthTest::testRegistrationFailureEmptyEmail()
* AuthTest::testRegistrationFailureEmptyPassword()
* AuthTest::testRegistrationFailureEmptyConfirmPassword()
* AuthTest::testRegistrationFailureEmptyAllFields()
* AuthTest::testRegistrationFailureInvalidEmail()
* AuthTest::testRegistrationFailureInvalidEmail2()
* AuthTest::testRegistrationFailureShortPassword()
* AuthTest::testRegistrationFailureDifferentConfirmPassword()

* AuthTest::testLoginSuccess()
* AuthTest::testLoginFailureEmail()
* AuthTest::testLoginFailurePassword()
* AuthTest::testLoginFailurePasswordAndEmail()
* AuthTest::testLoginFailureEmptyEmail()
* AuthTest::testLoginFailureEmptyPassword()
* AuthTest::testLoginFailureFieldsAllEmpty()

### Issue #11: As a user or a guest, I want to see all the questions that were asked by other users.
* QuestionAndReplyListingsTest::testListingNoQuestions()
* QuestionAndReplyListingsTest::testListingAllQuestionsAsGuest()
* QuestionAndReplyListingsTest::testListingAllQuestionsAsUser()

### Issue #13: As a user, I want to be able to like or dislike replies.
* LikeDislikeTest::testLikeGuest()
* LikeDislikeTest::testDislikeGuest()
* LikeDislikeTest::testLikeUser()
* LikeDislikeTest::testDislikeUser()
* LikeDislikeTest::testSwitchOpinionUser()
* LikeDislikeTest::testSeveralLikeClicksUser()
* LikeDislikeTest::testSeveralDislikeClicksUser()
* LikeDislikeTest::testLikeOwner()
* LikeDislikeTest::testSeveralLikeClicksOwner()
* LikeDislikeTest::testDislikeOwner()
* LikeDislikeTest::testSeveralDislikeClicksOwner()

### Issue #14: As the owner of a question, I want to be able to Accept, Reject or Normalize a reply I got.
* AcceptRejectTest::testAcceptIconGuest()
* AcceptRejectTest::testNormalizeIconGuest()
* AcceptRejectTest::testRejectIconGuest()
* AcceptRejectTest::testAcceptIconAuthenticatedNotOwner()
* AcceptRejectTest::testNormalizeIconAuthenticatedNotOwner()
* AcceptRejectTest::testRejectIconAuthenticatedNotOwner()
* AcceptRejectTest::testAcceptReplyAuthenticatedOwner()
* AcceptRejectTest::testNormalizeReplyAuthenticatedOwner()
* AcceptRejectTest::testRejectReplyAuthenticatedOwner()
* AcceptRejectTest::testClickAcceptTwiceOwner()
* AcceptRejectTest::testAcceptResultGuest()
* AcceptRejectTest::tesRejectResultGuest()
* AcceptRejectTest::testAcceptResultAuthenticatedNotOwner()
* AcceptRejectTest::testRejectResultAuthenticatedNotOwner()
* AcceptRejectTest::testAcceptResultAuthenticatedClick()
* AcceptRejectTest::testRejectResultAuthenticatedClick()

### Issue #16: As a user or a guest, I want to see all the replies related to a question.
* QuestionAndReplyListingsTest::testDisplayQuestionInfoWithoutRepliesAsAGuest()
* QuestionAndReplyListingsTest::testDisplayQuestionInfoWithRepliesAsAGuest()
* QuestionAndReplyListingsTest::testDisplayQuestionInfoAsAUserMultipleReplies()

### Issue #17: As a user, I want to be able to reply to a question.
* ReplyTest::testReplyFailureNotAuthenticated()
* ReplyTest::testReplyFailureEmptyBody()
* ReplyTest::testReplySuccessfullReply()

### Issue #19: As a user, I want to be able to publish a new question. 
* AddQuestionTest::testFailureAddQuestionNotAuthenticated()
* AddQuestionTest::testFailureAddQuestionNoTitle()
* AddQuestionTest::testFailureAddQuestionNoContent()
* AddQuestionTest::testSuccessValidNewQuestionNoLabels()
* AddQuestionTest::testSuccessValidNewQuestionAllFields()

### Issue #22: As a user, I want to see all the questions I ever asked in my user page.
* ProfileTest::testListingNoQuestionInDatabase()
* ProfileTest::testListingNoQuestionFromUser()
* ProfileTest::testListingUserQuestions()

### Issue #28: As a user or a guest, I want to be able to search through the questions.
* SearchTest::testSearchEmpty()
* SearchTest::testSearchMatchWordZero()
* SearchTest::testSearchMatchWordOne()
* SearchTest::testSearchMatchWordAll()
* SearchTest::testSearchMatchPartWordZero()
* SearchTest::testSearchMatchPartWordOne()
* SearchTest::testSearchMatchPartWordAll()
* SearchTest::testSearchMatchMultipleWordsZero()
* SearchTest::testSearchMatchMultipleWordsOne()
* SearchTest::testSearchMatchMultipleWordsAll()

### Issue #47: As a user or a guest, I want to be able to classify questions by labels.
* LabelTest::testListingAllLabels()
* LabelTest::testListingAllLabelsTrimmed()
* LabelTest::testDisplayQuestionWithSpecificLabel()
* LabelTest::testDisplaySeveralQuestionsWithSpecificLabel()
* LabelTest::testDisplayAllQuestionsLabelClickedTwice()

### Issue #81: As a user or a guest, I want to be able to filter the question listing.
* QuestionFilteringTest::testDefaultFiltering()
* QuestionFilteringTest::testLastUpdatedAscending()
* QuestionFilteringTest::testLastUpdatedDescending()
* QuestionFilteringTest::testTitleAscending()
* QuestionFilteringTest::testTitleDescending()
* QuestionFilteringTest::testRepliesAscending()
* QuestionFilteringTest::testRepliesDescending()
* QuestionFilteringTest::testDateCreatedAscending()
* QuestionFilteringTest::testDateCreatedDescending()

### Issue #82: As a user, I want to be able to edit my profile.
* ProfileTest::testCancelButtonNameNotSaved()
* ProfileTest::testCancelButtonEmailNotSaved()
* ProfileTest::testCancelButtonPasswordNotSaved()
* ProfileTest::testSaveButtonEmptyName()
* ProfileTest::testSaveButtonEmptyEmail()
* ProfileTest::testSaveButtonChangeName()
* ProfileTest::testSaveButtonChangeEmail()
* ProfileTest::testSaveButtonEmailNoSymbol()
* ProfileTest::testSaveButtonEmailNoCom()
* ProfileTest::testSaveButtonAllEmpty()
* ProfileTest::testSaveButtonShortPassword()
* ProfileTest::testSaveButtonNoNumbersPassword()
* ProfileTest::testSaveButtonChangePassword()
* ProfileTest::testSaveButtonChangeAllFields()
