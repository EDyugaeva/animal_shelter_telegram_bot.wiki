# Functionality for the user

## Stage 0. Query definition

This is the entry point for the bot to communicate with the user.
* The bot welcomes a new user, introduces itself and asks the user to choose a shelter:

   - Shelter for cats
   - Dog shelter

  You can't choose both

* Next, the bot displays a set of keys with options:

1. Show information about the shelter
2. How to adopt an animal from a shelter
3. Send a report about pet condition
4. Call for a volunteer

* If none of the options 1-3 is suitable, then the bot can call a volunteer
* If the user has already contacted the shelter before, then a new cycle begins with the set of keys

## Stage 1. Consultation with a new user

At this stage, the bot provides introductory information about the shelter: where it is located, how and when it works, what are the rules for entering the shelter, the rules for staying inside and communicating with the animal.
  * The bot can tell you about the shelter
  * The bot can give the shelter's work schedule and address, directions
  * The bot can give out the contact details of the guard for issuing a pass to the car
  * The bot can issue general safety recommendations in the shelter
  * The bot can accept and record contact information for communication
  * If the bot cannot answer the client's questions, you can call a volunteer

## Stage 2. Consultation with a potential owner of a shelter's animal

At this stage, the bot helps potential adopters of an animal from a shelter deal with bureaucratic (drawing up a contract) and everyday (how to prepare for life with an animal) issues.
  * The bot can issue the rules of acquaintance with the animal before taking it from the shelter
  * The bot can issue a list of documents required in order to adopt an animal from a shelter
  * The bot can issue a list of recommendations for transporting the animal
  * The bot can give a list of recommendations for home improvement for a puppy/kitten
  * The bot can issue a list of home improvement recommendations for an adult animal
  * The bot can issue a list of recommendations for furnishing a home for an animal with disabilities (vision, movement)
  * The bot can give advice to the cynologist on the initial communication with the dog
  * The bot can issue recommendations on proven cynologists for further contact with them 
  * The bot can issue a list of reasons for refusing to take an animal from a shelter
  * The bot can accept and record contact information for communication
  * If the bot cannot answer the client's questions, you can call a volunteer

## Stage 3. Maintaining a pet
After the new adopter took the animal from the shelter, he is obliged to send information about how the animal feels in the new place within a month (probationary period). The daily report includes the following information:
  * Photo of an animal
  * Animal diet
  * General well-being and getting used to a new place
  * Change in behaviour: abandoning old habits, acquiring new ones

The report must be sent every day, there are no restrictions in the day on the time for submitting the report. Every day, volunteers review all submitted reports after 21.00. If the adopter did not fill out the report properly, the volunteer can give feedback through the bot in the standard form: “Dear adopter, we noticed that you are not filling out the report in as much detail as necessary. Please take a more responsible approach to this activity. Otherwise, shelter volunteers will be required to personally check the conditions of the animal.”
The user enters the database of new adopters through a volunteer who brings him there.
The task of the bot is to accept information as input and, if the user does not send information, remind about it, and if more than 2 days pass, then send a request to the volunteer to contact the adoptive parent.
Once the 30 day period ends, the volunteers decide whether the animal stays with the owner or not. The probationary period may be passed, may be extended for another 14 or 30 days, or may not be passed.

  * Bot can send a daily report form
  * If the user sent only a photo, then the bot can request a text
  * If the user sent only text, then the bot can request a photo
  * The bot can issue a warning that the report is filled out poorly (made by a volunteer): “Dear adopter, we noticed that you fill out the report in as much detail as necessary. Please take a more responsible approach to this activity. Otherwise, the shelter volunteers will be required to personally check the conditions of the animal.”
  * If the adopter has passed the trial period, then the bot congratulates him with a standard message
  * If the adopter was assigned an additional probationary period, the bot informs him and indicates the number of additional days (14 or 30 days).
  * If the adopter has not passed the trial period, the bot notifies him of this and gives instructions on further steps.
  * If the bot cannot answer the client's questions, you can call a volunteer

## Algorithm of application

![AlgorythmENG](https://user-images.githubusercontent.com/98763717/180611152-a9aadd2e-fb42-408a-97ed-35a4a8bef530.jpg)



