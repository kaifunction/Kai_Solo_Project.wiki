# **User Stories**

## **Users**

### **Sign Up**

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
> * When I'm on the /signup page:
> > * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the sign-up form.
> > > * So that I can seamlessly access the site's functionality
> * When I enter invalid data on the sign-up form:
> > * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
> > > * So that I can try again without needing to refill forms I entered valid data into.

### **Log in**
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
> * When I'm on the /login page:
> > * I would like to be able to enter my email and password on a clearly laid out form.
> > * I would like the website to log me in upon successful completion of the lob-up form.
> > > * So that I can seamlessly access the site's functionality
> * When I enter invalid data on the log-up form:
> > * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
> > > * So that I can try again without needing to refill forms I entered valid data into.

### **Demo User**
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
> > * When I'm on either the /signup or /login pages:
> > > * I can click on a Demo User button to log me in and allow me access as a normal user.
> > > > * So that I can test the site's features and functionality without needing to stop and enter credentials.

### **Log Out**
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
> * While on any page of the site:
> > * I can log out of my account and be redirected to a page displaying recent FauxTweets.
> > > * So that I can easily log out to keep my information secure.

## **1. Pins**
### **1. Viewing Songs**
* As a logged-out user, I want to be able to view a selection of the most recent Pins.
> * When I'm on the /home page:
> > * I can view recent pins.

* As a logged-in user, I want to be able to view a custom home page containing:
> * When I'm on the /home page:
> > * I can view my favorite pins and some related pins.

### **2. Create Pins**
* As a logged-in user, I want to be able to post new Pins.
> * When I'm on the /pin-creation-tool page:
> > * I can post a new pin.
> > > * Able to specify: Title, Description, Link, Board, and Tagged topics.
> > > * Able to upload: Image.


### **3. Updating Pins**
* As a logged-in user, I would like the ability to edit my Pins. This can be achieved by navigating to my user profile page (/:userid) and clicking on a designated "Created" button. This button should redirect me to a page displaying all the Pins I have created, where I can then select and edit the specific Pin by clicking on the "Edit Pin" option.
> * When I'm on the /:userId/_created pages:
> > * I can click the pin thumbnail to redirect to the edit page(/pin/:pinId).
> > > * I can click "Edit" to make permanent changes to the pin.
> > > * I can fix any errors I make in my song uploads, replace the file, etc.


### **4. Deleting Pins**
* As a logged-in user, I would like the ability to delete my Pins. This can be achieved by navigating to my user profile page (/:userid) and clicking on a designated "Created" button. This button should redirect me to a page displaying all the Pins I have created, where I can then delete the specific Pin by clicking on the "Delete" option.
> * When I'm on the /:userId/_created pages:
> > * I can click the pin thumbnail to redirect to the edit page(/pin/:pinId).
> > > * I can click "Delete" to make permanent changes to the pin.
> > > * All the comments are also be deleted by cascade.


## **2. Comments**
### **1. Viewing a pin's comments**
* As a logged-in or logged-out, I want to be able to view all of the comments by the pin. 
> * When I'm on the /pin/:pinId page:
> > * I can view the ten most recently posted comments(sorted by created_at time).

### **2. Creating Comments**
* As a logged-in user. I want to be able to post a new comment.
> * When I'm on the /pin/:pinId page:
> > * I should be able to click on the "Add a comment" input.
> > * I can write and submit a new comment on a pin.
> > * So that I can share my comments.

### **3. Updating Comments**
* As a logged-in user. I want to be able to edit my comments.
> * When I'm on the /pin/:pinId page:
> > * I should be able to click on the "Edit Comment" button.
> > > * I can click "Edit" to make permanent changes to comments that I have posted.
> > > > * So that I can fix any errors I make in my comments.  

### **4. Deleting Comments**
* As a logged-in user. I want to be able to delete my comments.
> * When I'm on the /pin/:pinId page:
> > * I should be able to click on the "Delete Comment" button.
> > > * I can click "Delete" to permanently delete a comment I have posted.
> > > > * So that when I realize I shouldn't have publicly said something, I can easily remove it.