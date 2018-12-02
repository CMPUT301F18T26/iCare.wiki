### Milestone 3: Nov 2, 2018
- [X] TA Feedback addressed - Talked to TA about the issues he had with our storyboard, we were told he will get back to us on this issue. Added riskier items such as offline mode, server connection to Release Planning.
- [X] OOAD Model Skeleton - Completed, will most likely change as more work is done.
- [X] Unit Test cases for Model completed. More tests will be added later.
- [X] Project UML - All of the UML for the models and controllers has been created. As we begin to do more work on the project, more elements to the UML will be added as the need for them arises.

### Milestone 4: Nov 20, 2018
- [X] TA Feedback addressed - Clarification added to the UML diagram, some model tests expanded and tests for intents have been added.
- [X] Finish models for the whole app
- [X] Establish connection and communication with Server
- [X] Use Case 1: AddNewProblem
- [X] Use Case 2: ViewProblems
- [X] Use Case 3: EditProblem
- [X] Use Case 4: DeleteProblem
- [X] Start Use Case 5: AddNewRecord - Started it. Use case partially done, user cannot add images, geolocation or body location
- [X] Use Case 6: ViewRecordsAssociatedWithProblem
- [X] Use Case 8: AddNewUserAccount
- [X] Use Case 21: LogIn 
- [X] Start Use Case 10: ShowContactInformationForUser - Started it. Use case partially done, a user can view their own profile info, but not someone else's profile info. Will be completed in Part 5.
- [X] Use Case 9: EditContactInformation
- [X] Use Case 13: ViewAssignedPatients
- [X] Use Case 14: AddNewPatient

### Milestone 3: Dec 3, 2018
- [X] TA Feedback addressed - Not much to address, but has been addressed
- [X] Tackle Offline Mode in general - Finished
- [X] Finish - Use Case 5: AddNewRecord
- [X] Finish - Use Case 10: ShowContactInformationForUser
- [X] Use Case 7: MakeSlideshowOfPhotoRecordsOfProblem
- [X] Use Case 17: ViewGeoLocationForRecord
- [X] Use Case 18: ViewGeoLocationForAllRecords
- [ ] Use Case 19: UploadBodyLocationPhotos  - See note below as to why it is not completed
- [X] Use Case 20: ViewBodyLocationOfRecord
- [X] Use Case 11: FetchProblemsAndRecordsWithAllKeywords
- [X] Use Case 12: FetchProblemsAndRecordsWithKeyWordsAndGeoLocation
- [X] Use Case 15: ViewProblemsForPatients
- [X] Use Case 16: AddCommentToProblem
- [X] Use Case 22: [GenerateSingleUseCode](#GenerateSingleUseCode)
- [ ] Use Case 23: [RemoveBodyLocationPhotos](#RemoveBodyLocationPhotos) - See note below as to why it is not completed
- [X] Use Case 24: [SystemUsesElasticSearchForServer](#SystemUsesElasticSearchForServer)

### Future:
- Use Case 19: Use case 19 was not completed because we would need to implement Visual Recognition to see where all the limbs of a user are on a photo and then assign a label to that part of a photo. This is due to the fact that in case a photos change, we can still search by body location on different photos. So, for now, we have implemented a simpler system to select body locations on records.

- Use Case 23: Can only be implemented after upload body location photos have been implemented.