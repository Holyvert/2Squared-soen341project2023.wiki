1. User Story: As a user, I would like to login in to my own account either as a student, a company or an admin in order to access personalized information.  
https://github.com/Holyvert/2Squared-soen341project2023/issues/5  

    Risks, probability, and impact: 
    The risks of this implementation are **_medium_**. One of the main risks of this user story is to miss the distinction between users: student, 
    company and admin. It is very important to implement this feature correctly, since a mix up between users would result in the fail of main 
    functionality for any user. This is a necessary and core feature since this is what allows user to access their personal account. 
    Therefore, the impact is **_high_**. The probability of completing this user story is 70% since there are many dependencies related to this user 
    story. For example, all the pages for the different users and the login page with sign in and sign out need to be completed for this to work as well 
    as authentication.   
    Since there's not authentication, we had to change who can read/write to the firestore, which means anyone can get in
    Solution/Countermeasure: We'll add authentication and this will solve the issue, because anyone who will try to access the firestore will be 
    authenticated, which means we'll be able to change the read/write permissions. 
 

    Tasks:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/53

2. User Story: As a student, I would like to browse through the job postings to view all of the available jobs.  
https://github.com/Holyvert/2Squared-soen341project2023/issues/6   

    Risks, probability, impact:  
    The risks of this implementation are **_low_**. This is a necessary and core feature.  
    The impact is **_very high_** since viewing the job postings is arguably the most important part of this application.  
    The probability of completing this user story is around **_75%_** since there are some dependencies on a few tasks such as the 
    front- end landing page to view the posts. The page to create the post by the employers and all the back-end tasks related 
    to create, edit, read and delete.
 
    Tasks:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/16  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/15  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/14  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/13

3. User Story: As an employer, I want to upload job postings so that students can view and apply to them.  
https://github.com/Holyvert/2Squared-soen341project2023/issues/7   
    Risks, probability, impact:   
    The risk is that some of the new postings can have the same ID as some of the postings that exist. Countermeasure is that we added the                while loop that checks for already existing IDs. 

    Linked User Story: As a student, I would like to apply to job-posts.   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/41 
     Risks, probability, impact:     
     The risks is a student can apply twice to the same postings. Countermeasure is we will delete the button on page once "apply" is clicked and we will check if the post is already in the database in JobsApplied node of the student.
 
    Tasks related to #41:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/50  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/56  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/57  
    
    Linked User Story: As an employer, I would like to select the students that have applied to my posts to interview  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/42    
    Risks, probability, impact:    
    The risk is that the employer can select a student for interview multiple times. Our countermeasure is that the student will be deleted from the candidates property in the database and will be added to the selectedForInterview property.
     
    Tasks related to #42:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/49   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/51    
    https://github.com/Holyvert/2Squared-soen341project2023/issues/52

    Linked User Story: As an employer, I would like to edit my posts after uploading them   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/43  

    Risks, probability, impact:      
    The risk is that the employer can edit their posts without uploading an image since the image is not autofilled. The countermeasure is that we added a required attribute for the Image.
    
    Tasks related to #43:   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/44  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/45  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/46  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/47    

    Linked user Story: As an employer, I would like to delete my post after uploading  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/48    
    
    Risks, probability, impact:     
    The risk is that it deletes the post and the student still has it in their appliedTo attribute. The countermeasure is that we check in the database if there is a value in the appliedTo values exists in the job postings node, if not we delete it from the appliedTo in the Student.


    Tasks related to #48:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/54  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/55  

    Linked user Story: As a student, I would like get informed if I have been selected for interview   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/59  
   
    Tasks related to #59:   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/60  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/61
  
    Tasks related #7:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/12   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/11    
    https://github.com/Holyvert/2Squared-soen341project2023/issues/10  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/40


4. User Story: As an admin, I want to be able to oversee all user profiles and job postings (ex: add or modify job  
 postings)  
https://github.com/Holyvert/2Squared-soen341project2023/issues/8   

    Linked User Story: User Story: As a student, I would like to manage my profile after logging in 
    https://github.com/Holyvert/2Squared-soen341project2023/issues/17   

    Risks, probability, impact and two countermeasures: 
    The probability of completing this task is 65% since this issue is dependent on a lot of tasks being completed beforehand like the tasks pertaining 
    to the first and second user story shown in this document. The impact is **_medium_** since while it is extremely important to have an admin for full 
    control of the overview, many of the functionalities would still be present without this component. The risk is **_low_**. Besides making sure that 
    only admin can access these features the risks related to this user story is low. A countermeasure to assure that all the functionalities of admin 
    are working is to implement testing like unit testing and integration testing to assure that all components of admin are working properly like adding 
    and deleting user, posting as well as editing purposes. 

    Tasks related to #17:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/18  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/19  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/20

    Linked User Story: User Story: As an employer, I would like to manage my profile after logging in  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/29


