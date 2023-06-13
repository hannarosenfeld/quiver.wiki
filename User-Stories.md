# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Questions

### Create Questions

* As a logged in user, I want to be able to post new questions.
  * When I'm on the homepage:
    * I can write and submit a new question.
      * So that I can ask other users to answer it.

### Viewing Questions

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent questions.
  * When I'm on the homepage:
    * I can view the ten most recent questions.
      * So that I can read questions and answer the questions of my interest groups and people I follow.

* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers and upvotes.
  * When I'm on the `/:question-title` page:
    * I can view the content of the question, as well as the associated answers and upvotes.
      * So that I can read and interact with the thoughts of other users, and add my own thoughts in the comments.

### Updating Questions

* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the question anywhere that question appears.
  * When I'm on the `/:question-title` and it is my question, or i am on the `/profile/:username/questions` page looking at my feed:
    * I can click "Edit" to make permanent changes to the question I have posted.
      * So that I can fix any errors I make in my questions.

### Deleting questions

* As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that my question appears.
  * When I'm on the `/:question-title` and it is my question, or i am on the `/profile/:username` page looking at my feed:
    * I can click "Delete" to permanently delete a questions I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.




## Answers

### Create Answers

* As a logged in user, I want to be able to post new Answers.
  * When I'm on the homepage:
    * I can write and submit a new answer.

### Viewing Answers
* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent answers.
  * When I'm on the homepage:
    * I can view recent answers.
      * So that I can read and comment on the answers.

* As a logged in _or_ logged out user, I want to be able to view a answer.
  * When I'm on the `/:question-title` page:
    * I can view the content of the question, as well as the associated answers and upvotes.
      * So that I can read and interact with the thoughts of my friends, and add my own thoughts in the comments.

### Updating Answers
* As a logged in user, I want to be able to edit my Answers by clicking an Edit button associated with the question anywhere that question appears.
  * When I'm on the `/:question-title` and it is my answer to a question, or i am on the `/profile/:username/answers` or the home page looking at my feed:
    * I can click "Edit" to make permanent changes to the answer I have posted.
      * So that I can fix any errors I make in my answers.

### Deleting Answers
* As a logged in user, I want to be able to delete my answers by clicking a Delete button associated with the answer.
  * When I'm on the `/:question-title` and it is my question, or i am on the `/profile/:username` page looking at my feed:
    * I can click "Delete" to permanently delete a answers I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.