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
    The risk is that some of the new postings can have the same ID as some of the postings that exist. Countermeasure is that we added the                
    while loop that checks for already existing IDs. The risks of this implementation are **_medium_**. The probability of completing this user story is 
    around **_90%_**. Uploading posting that the company create is the first thing beside registration that needs to be done in order for the entire 
    process to work. Therefore, the impact is **_high_** since this is one of the initial task to be completed. 

    Linked User Story: As a student, I would like to apply to job-posts.   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/41   

     Risks, probability, impact:     
     The risks is a student can apply twice to the same postings. Countermeasure is we will delete the button on page once "apply" is clicked and we will 
     check if the post is already in the database in JobsApplied node of the student. The risks of this implementation are **_low_**. There is no risks 
     that can be attributed to this implementation. It is simple logic that adds values to attributes to the student and job posting database. So it is 
     low risk high reward. Thus, since this is a core feature of our site, this is **_high_** impact user story. The probability of completing this user 
     story is around **_65%_**, since in order to have this features, there are some dependencies, like having an employer create postings and displaying 
     the potential postings on the  landing page. 
 
    Tasks related to #41:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/50  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/56  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/57  
    
    Linked User Story: As an employer, I would like to select the students that have applied to my posts to interview  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/42    

    Risks, probability, impact:    
    The risk is that the employer can select a student for interview multiple times. Our countermeasure is that the student will be deleted from the 
    candidates property in the database and will be added to the selectedForInterview property. The risks of this implementation are **_low_** since the 
    solution to this has been already sorted and the fix is additional logic when adding student to interview section. This user story is **_high_** 
    impact since this is the end goal of service, the be selected for interview and eventually chosen for the job. The probability of completing this 
    user story is necessary, but this is one of the later tasks to be done and has many dependencies/task that need to be done beforehand. Therefore, the 
    probability is **_60%_**. 
     
    Tasks related to #42:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/49   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/51    
    https://github.com/Holyvert/2Squared-soen341project2023/issues/52

    Linked User Story: As an employer, I would like to edit my posts after uploading them   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/43  

    Risks, probability, impact:      
    The risk is that the employer can edit their posts without uploading an image since the image is not autofilled. The countermeasure is that we added 
    a required attribute for the image. This is a **_low_** impact user story, since this function isn't technically necessary since they could just be 
    able to delete and create new one. The risk is **_medium_** since it is important to have the edit function work properly and not add another post 
    instead of deleting because this can cause further problems. The probability of completion is **_75%_** since we need to have completed the job 
    posting creation logic before finishing this one.
    
    Tasks related to #43:   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/44  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/45  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/46  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/47    

    Linked user Story: As an employer, I would like to delete my post after uploading  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/48    
    
    Risks, probability, impact:     
    The risk is that it deletes the post and the student still has it in their appliedTo attribute. The countermeasure is that we check in the database 
    if there is a value in the appliedTo values exists in the job postings node, if not we delete it from the appliedTo in the Student. This is a 
    **_low_** impact user story, since this function isn't technically necessary if they do not mess up there creation. The risk is 
    **_medium_** since it is important to have the edit function work properly and properly delete the posting so that students do not apply to an 
    inactive job posting. The probability of completion is **_75%_** since we need to have completed the job posting creation logic before finishing this 
    one.


    Tasks related to #48:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/54  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/55  

    Linked user Story: As a student, I would like get informed if I have been selected for interview   
    https://github.com/Holyvert/2Squared-soen341project2023/issues/59  
  
    Risks, probability, impact:     
    The risk here is that a student who has not applied gets notified of an interview. The countermeasure is that we will properly add the students name 
    into the specific posting itself into a list "students" so that the posting knows exactly who applies to this. Therefore, when an employer chooses, 
    he will only chose from the students who have applied to this posting. This is a **_high_** impact user story, since this function is necessary core 
    feature of our service. The risk is **_high_** since it is important to properly select someone for interview since if not done properly, huge 
    repercussions will come from this mistake. The probability of completion is **_65%_** since we need to have completed a large portion of the work 
    before inserting this function.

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

    Risks, probability, impact and two countermeasures:  
    The risk of this user story is making sure no one can become admin and be able to oversee and change data within the service. A countermeasure to 
    this is using firebase as the admin feature and therefore, only people who have been given access can look at this data and have this power. The 
    impact of this user story is **_high_** since it is a crucial feature to have a person given high power to fix potential issue with a customer. The 
    risk is **_high_** since if done incorrectly, we could potential leave our website in a vulnerable position. The probability of completion is high, 
    **_90%_** since this is done with firebase, so we can have this done early on in the project development.

    Linked User Story: User Story: As a student, I would like to manage my profile after logging in 
    https://github.com/Holyvert/2Squared-soen341project2023/issues/17   

    Risks, probability, impact and two countermeasures:    
    The probability of completing this task is **_65%_** since this issue is dependent on a lot of tasks being completed beforehand like the tasks 
    pertaining 
    to the first and second user story shown in this document. The impact is **_medium_** since while it is extremely important to have an admin for full 
    control of the overview, many of the functionalities would still be present without this component. The risk is **_medium_**. We must make sure 
    that only admin can access these features the risks related to this user story is medium since for student it is important they show their 
    information like program and CV for employer to make a wise choice when selecting for interview. A countermeasure to assure that all the 
    functionalities of editing profile are working is to implement testing like unit testing and integration testing to assure that all components of 
    editing are being used properly. 

    Tasks related to #17:  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/18  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/19  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/20

    Linked User Story: User Story: As an employer, I would like to manage my profile after logging in  
    https://github.com/Holyvert/2Squared-soen341project2023/issues/29  

    Risks, probability, impact and two countermeasures:  
    The probability of completing this task is **_65%_** since this issue is dependent on a lot of tasks being completed beforehand like the tasks 
    pertaining 
    to the first and second user story shown in this document. The impact is **_medium_** since while it is extremely important to have an admin for full 
    control of the overview, many of the functionalities would still be present without this component. The risk is **_low_**. Besides making sure that 
    only admin can access these features the risks related to this user story is low. The profile for the employer is less important than the student 
    since no one is picking their job based an the employer profile and just the postings. A countermeasure to assure that all the functionalities of 
    admin are working is to implement testing like unit testing and integration testing to assure that all components of editing the employer profile are 
    working properly. 

5. User Story: As a student, I would like to save posts to a favorite section (Additional Feature):  
https://github.com/Holyvert/2Squared-soen341project2023/issues/111  

    Risks, probability, impact and two countermeasures:  
    There is little risk to this user story as it is an additional feature and it is merely adding a post to a new section. It is important to add the 
    remove functionality since it would be annoying for a student if it were not implement. Therefore, the risk of this user story is **_low_**. The 
    impact of this user story is also **_low_** since it is not a necessary feature. The probability of completing this user story is high, like 
    **_90%_**, since the logic has already been done in the add to applied section. In order to limit the risk of this user story, we can do unit test to 
    remove and add posts to favorite section.  


6. User Story: As a user, I would like to search posts in a search bar to easily find what I want specifically.  
https://github.com/Holyvert/2Squared-soen341project2023/issues/112  

    Risks, probability, impact and two countermeasures:  
    There is little risk to this user story as it is an additional feature and it is merely narrowing the search of posts. It is important to make sure 
    that posts are showing up based on the keywords provided. Therefore, the risk of this user story is **_low_**. The impact of this user story is also 
    **_low_** since it is not a necessary feature and the site would work perfectly well without it. The probability of completing this user story is 
    medium, like **_80%_**, since the logic has not already been completed, however angular provides help with the search bar, so it should not be a 
    problem. A countermeasure to limit the risk of this user story would be to create unit tests that search based on position, title or company and 
    makes sure the available posting are correct.  


