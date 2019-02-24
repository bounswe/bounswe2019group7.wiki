# GLOSSARY 

* **Annotation:** A term refer to documentation and comments that may be found on code logic.
* **Basic Users:** A person who is registered and able to access the basic functionalities of the platform.
* **Events:** The section which users can chase economic events with different significance levels.
* **My Investments:** The section which users be able to invest on any trading equipment, make a buy order for a specified rate, and set stop/loss limits.
* **Prediction Success Rate:** The rate of prediction success which can be seen in the user profile.
* **Portfolio:** A range of investments held by a user.
* **Profile:** The page which contains user informations.
* **Profit/Loss:** Amount whether the user lose or gain in any trading equipment.
* **Recommendation System:** It recommends articles or trading equipment to the users based on their histories.
* **Semantic Search:** It tries to find semantically similar users and trading equipment based on the context information provided in the semantic tags.
* **Traders Platform:**  Lets people follow and trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies. 
* **Trading Equipment:** Indices, stocks, ETFs, commodities, currencies, funds, bonds, cryptocurrencies etc.
* **Trading Users:**  A person who is registered and addition to basic user trading users should be able to invest in any
trading equipment. 

***

# 1.FUNCTIONAL REQUIREMENTS

## 1.1. Users
	
### 1.1.1. User Types
**1.1.1.1. Basic Users** <br>
   1.1.1.1.1. Shall have a “Profit/Loss” section. <br>
   1.1.1.1.2. Shall have at least one Portfolio. <br>
   1.1.1.1.3. Shall have an “Events” section.<br>
   1.1.1.1.4. Shall be able to follow other users.<br>

**1.1.1.2. Trading Users** <br>
   1.1.1.2.1. Shall have a “Profit/Loss” section.<br>
   1.1.1.2.2. Shall have at least one Portfolio.<br>
   1.1.1.2.3. Shall have an “Events” section.<br>
   1.1.1.2.4. Shall have a “My Investments” section.<br>
   1.1.1.2.5. Shall be able to follow other users.<br>

**1.1.1.3. Guests**<br>
   1.1.1.3.1. Shall be able to view the price of a trading equipment.<br>
   1.1.1.3.2. Shall be able to read user comments about trading. equipment.<br>

### 1.1.2. Authentication
		
**1.1.2.1. Sign Up** <br>
   1.1.2.1.1. Basic Users shall provide their name, surname, e-mail address, and location.<br>
   1.1.2.1.2. Trading Users shall provide their name, surname, e-mail address, location(by specifying it on Google Maps), IBAN and TR Identity Number.<br>
   1.1.2.1.3. Users should be able to use Google account to retrieve necessary information for signing up.<br>
		
**1.1.2.2. Sign In**<br>
   1.1.2.2.1. Basic users and trading users should be able to use Google account to retrieve necessary information for signing in.<br>

### 1.1.3. Profile
   1.1.3.1. Can be either public or private to other users.<br>
   1.1.3.2. In order to see the contents in a private user profile, user should be followed.<br>
   1.1.3.3. Basic users and trading users’ prediction success rate shall be visible in their profile page.<br>
		
### 1.1.4. Portfolio
   1.1.4.1.  Basic users and trading users shall be able to rename their portfolio.<br>
   1.1.4.2.  Basic users and trading users shall be able to add any trading equipment to their portfolio.<br>
   1.1.4.3.  Basic users and trading users shall be able to share their portfolio in their profile page.<br>
   1.1.4.4.  Basic users and trading users shall be able to follow other users shared portfolio.<br>

### 1.1.5. Profit/Loss Section
   1.1.5.1. Shall be private to user.<br>
   1.1.5.2. Basic users shall be able to see their profit/loss amount in terms of the currency they choose by manually entering their investments.<br>
   1.1.5.3. Trading users shall be able to see their profit/loss amount in terms of the currency they choose by both manually entering their investments and using the investments they made in the Traders Platform.<br>

## 1.2. Trading
   1.2.1. Trading users shall trade and follow any trading equipment that is available in the action time.<br>

## 1.3. Sharing Ideas
   1.3.1 Basic users and trading users (registered users) shall be able to share ideas as an article.<br>
## 1.4. Comments
   1.4.1. Basic users and trading users shall be able to comment about trading equipments.<br>
   1.4.2. Basic users and trading users shall be able to comment about articles.<br>
## 1.5. Notifications
   1.5.1 The system shall notify users in accordance with alerts.<br>
   1.5.2 What is the type of the notification? OS notification on android? Browser notification in frontend? Or just notification in the application?<br>
   1.5.3 Users shall activate/deactivate notifications?<br>
   1.5.4 Is it possible to set more than one alerts for a trading equipment?<br>
## 1.6. Predictions
   1.6.1 Each trading equipment shall include the prediction for future?.<br> 

## 1.7. Searching
   1.7.1 The application shall support location-based search.<br> 
   1.7.2 The application shall allow semantic search.<br> 
   1.7.3 Searching process shall consider all the information available in user profiles and trading equipment.<br> 

## 1.8. Trading Equipment
   1.8.1 The trading equipment available on the site is trade indices?, stocks?, ETFs?, commodities?, currencies?, funds?, bonds?, and cryptocurrencies?. <br>
   1.8.2 Each trading equipment shall include the information of the previous close, percentage change with the previous close, amount change with the previous close, day’s range, and moving averages.<br>

## 1.9. Recommendation System
### 1.9.1 Recommended People
   1.9.1.1 What are the evaluation objects of recommendations, which are the main evaluators? Followed people, the           person’s more reading article’s author, generally more reading article’s author or the most successful users?<br>
   1.9.1.2 How does recommendation suggestion algorithm run? <br>
### 1.9.2 Recommended Articles
   1.9.2.1 What are the evaluation objects of recommendations, which are the main evaluators? Followed people’s article, articles which are the same trading equipment as the person’s more reading articles’, generally more read articles or the most successful users’ article?<br>
   1.9.2.2 How does recommendation suggestion algorithm run? <br>
### 1.9.3 Recommended Trading Equipment
   1.9.3.1 Does it exist a trading equipment recommendation system, like the most evaluated trading equipment of week or month?<br>
## 1.10. Events
   1.10.1. Events shall have different significance levels.<br>
   1.10.2.  Basic users and trading users shall be able to filter events by considering their significance level and country base.<br>
   1.10.3.  Basic users and trading users shall be able to search events.<br>	
## 1.11. Investments
   1.11.1 Trading users shall be able to invest on any trading equipment, make a buy order for a specified rate, and set stop/loss limits. <br>
## 1.12. Follower System	
   1.12.1 Users shall be able to follow other users<br>
   1.12.2 Users shall be able to follow a trading equipment.<br>
   1.12.3 A private user profile shall be seen only by it’s followers.<br>
   1.12.4 The followers and followed users of a profile shall be in that profile? <br>
## 1.13. Database 
   1.13.1 System shall store user information in database.<br>
   1.13.2 System shall store trade equipments in database.<br>
   1.13.3 System shall store follower relations in database.<br>
   1.13.4 System shall store portfolios in database.<br>
   1.13.5 System shall store user histories in database.<br>
   1.13.6 System shall store user preferences in database.<br>
   1.13.7 Information in the database shall be able to be updated.<br>

# 2.NON-FUNCTIONAL REQUIREMENTS

## 2.1. Security
   2.1.1. E-mails for registration shall be valid and unique for each user.<br>
   2.1.2. Passwords shall be 8 characters long at least and contain at least one uppercase letter, one lower case letter and a digit.<br>
   2.1.3. Passwords shall be stored in an encrypted format in database.<br>
   2.1.4. data of the users shall be protected according to Law on the Protection of Personal Data.<br>

## 2.2. Performance
   2.2.1. Response time for any request shall be 5 seconds at most.<br>
	
## 2.3. Availability
   2.3.1. The application shall have web and mobile (Android) versions.<br>
   2.3.2. The system shall be compatible with the latest main versions of Google 
Chrome and Android.<br>
   2.3.3. The language of the system shall be English but it should also support Turkish 
characters at registration information.<br>

## 2.4. Annotations
   2.5.1. The application shall support  W3C Web Annotation Data Model and follow       
W3C Web Annotation Protocol.<br>

## 2.5. Privacy
   2.5.1. User profiles shall be either public or private to the other users. In order to see the contents in a private user profile, one should follow the private user.<br>