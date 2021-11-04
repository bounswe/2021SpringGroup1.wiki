# Requirements
## 1. Functional Requirements
<details>
<summary><strong>1.1 User Requirements</strong></summary> 

* **1.1.1 Account Features**
    * **1.1.1.1** Registration
        * **1.1.1.1.1** A user shall be able to register by providing a valid e-mail address, a username, and a strong password.
        * **1.1.1.1.2** Users enter their password 2 times to prevent typos.
        * **1.1.1.1.3** Users shall determine a unique username.
        * **1.1.1.1.4** Users must confirm their e-mail adresses.
        * **1.1.1.1.5** Users shall be able to register by providing their twitter or facebook social media accounts.

    * **1.1.1.2** Log in
        * **1.1.1.2.1** Users shall be able to log in to their account with their email/username and password.
        * **1.1.1.2.2** If a user logged in to their account with their phone, then the next time they open the app they will be logged in automatically.
        * **1.1.1.2.3** Users shall be able to login by providing their social media account which they used during registration.
        * **1.1.1.2.4** Users shall be redirected to their homepage after a successful login.

    * **1.1.1.3** Changing password/username
        * **1.1.1.3.1** Users shall be able to change their username if the username they wish to use is available.
        * **1.1.1.3.2** Users shall be able to change their password with e-mail confirmation.

    * **1.1.1.4** Account Privacy
        * **1.1.1.4.1** Users shall be able to make their profile public or private.
        * **1.1.1.4.2** Users shall be able to accept follow requests by permission or immediately.
        * **1.1.1.4.3** A user can block other users. Blocked users can't see the activities of that user and also can't message them.
        * **1.1.1.4.5** Users can choose whether their activities are public, private or followers only. (their likes/dislikes,posts, comments, the events they attended, etc.).
       * **1.1.1.4.6** Users can choose whether the list of groups they are a member of is public, private or followers only.
       * **1.1.1.4.7** Users need to accept the privacy policy before registration.
    
* **1.1.2 Community Features**
    * **1.1.2.1** A user shall be able to create a community by specifying a unique name, description and privacy status (public or private). After a successful creation, user shall be a moderator of that community.
    * **1.1.2.2** Users shall be able to join to any public community.
    * **1.1.2.2** In communities, users shall be able to share posts related to that community.
    * **1.1.2.3** In communities, users shall be able to comment and react(like) on other users posts.
* **1.1.3 Moderating Features**
    * **1.1.3.2** Communities can change moderators by using poll when necessary. 
    * **1.1.3.3** Moderators can ban users if the users engage in an ill behaviour.
    * **1.1.3.3** Moderators should be able to send users invitation to the community.
    * **1.1.3.3** Moderators should be able to send users invitation to the community.
* **1.2. Post Templates**
    * **1.2.7.9** Community moderators should be able to create post templates for their communities.
    * **1.2.7.9** Users should be able to list and select post templates during post creation.
    * **1.2.7.9** Post templates must support multiple data field types including but not limited to text, image, location.
* **1.2.9 Posts**
    * **1.2.7.1** Users should be able to see posts from that community in that communities page.
    * **1.2.7.1** Users should be able to create a post in a joined community by selecting a post template and filling out necessary fields.
    * **1.2.7.5** Users should be able to sort post by various criteria in post feeds.
    * **1.2.7.11** Users should be able to add existing tags to their posts.
    * **1.2.7.6** Users should be able to search for posts with keywords from search bar in post feeds.
    * **1.2.7.6** Users should be able to filter posts in terms of their communities, post templates, and the query methods defined for the data fields in the post template.
* **1.2.3 Searching**
    * **1.2.3.1** Users can search other user accounts.
    * **1.2.3.2** Users can search for communities.
    * **1.2.3.3** Users can search for posts in a community.
    * **1.2.3.4** Users can search for location.

* **1.2.4 Filtering**
    * **1.2.4.1** Users shall be able list and filter communities by
        * **1.2.4.1.1** Name
        * **1.2.4.1.2** Link
        * **1.2.4.1.3** Number of likes
        * **1.2.4.1.4** Number of comments
        * **1.2.4.1.5** Number of members
        * **1.2.4.1.6** Tags
        * **1.2.4.1.7** Location

* **1.2.5 Home Page**
    * **1.2.5.1** Users should be able to see posts from their communities in their home page.
    * **1.2.5.2** Users should be able to search for posts/users/communities from home pages search bar.
    * **1.2.5.3** Users should be able to like or comment to posts on their home page.
    * **1.2.5.4** Users should be able to filter posts by keyword or tags.

* **1.2.8 Settings Page**
    * **1.2.8.1** Users should be ablo to change their accounts privacy options.
    * **1.2.8.2** Users should be able to change mode of the app (light and dark mode).
    * **1.2.8.3** Users should be able to disable notifications for direct messages/new posts/pending requests etc.
    * **1.2.8.4** Users should be able to log out from the app.
    * **1.2.8.5** Users should be able to change their username if that name is availabble.
    * **1.2.8.6** Users should be able to add profile pictures from settings menu.
</details>
<details>
<summary><strong> 1.2 System Requirements </strong></summary> 

* **1.2.1 Notification**
    * **1.2.1.1** System notifies users when they get direct messages.
    * **1.2.1.2** System notifies users when there is a new post in their communities.
    * **1.2.1.3** System notifies users when people like their posts.
    * **1.2.1.4** System notifies users when people comment their posts.
    * **1.2.1.5** System notifies users when people like comments.
    * **1.2.1.6** System notifies users when people comment comments.
    * **1.2.1.7** System gives an option to users disallow notifications that come from
        * **1.2.1.7.1** direct messages
        * **1.2.1.7.2** posts
        * **1.2.1.7.3** comments
        * **1.2.1.7.4** likes

* **1.2.2 Recommendation**
    * **1.2.2.1** System recommends communities to the users according to their communities.
    * **1.2.2.2** System recommends the most followed communities to the users.
    * **1.2.2.3** System recommends posts to the users according to their likes or comments.
    * **1.2.2.4** System recommends the most followed posts to the users.
    * **1.2.2.5** System recommends users according to the users it follows.
    * **1.2.2.6** System recommends users when people comment their posts.



* **1.2.6 Users Subscribed Communities Page**
    * **1.2.6.1** Users should be able to see communities they subscribed.
    * **1.2.6.2** Users should be able to search for communities.
    * **1.2.6.3** Users should be able to see their role in that community (moderator or normal user)
    * **1.2.6.4** Users should be able to sort their communities by various criteria (latest activity/most popular/moderated communities first etc.)
    * **1.2.6.5** Users should be able to see how many post shared on that community after their last visit.



of the post templates.
    * **1.2.7.6** Users should be able to search for posts with keywords from search bar in post feeds.


</details>
        * **1.1.1.1.3** E-mail addresses of users must be unique.
       * **1.1.1.5.3** The username and profile picture of a user are both public.


## 2. Nonfunctional Requirements
<details>
<summary><strong> 2.1 Availability </strong></summary>

* **2.1.1** Application shall be available on Android based mobile application stores.
* **2.1.2** System shall be accessible using modern web browsers.

</details>

<details>
<summary><strong> 2.2 Standards </strong></summary>

* **2.2.1** The semantic taggings should be supported with [Wikidata.org](https://www.wikidata.org/wiki/Wikidata:Main_Page)
* **2.2.2** The system must follow the rules of [W3C Activity Streams Standards 2.0](https://www.w3.org/TR/2015/WD-activitystreams-core-20150129/)
</details>

<details>
<summary><strong> 2.3 Privacy </strong></summary>

* **2.3.1** Users shall agree to the User Terms & Policy Agreement.

</details>

<details>
<summary><strong> 2.4 Security </strong></summary>

* **2.4.1** Usernames and e-mails must be unique for each user. 
* **2.4.2** There should be roles which defines who can what.
* **2.4.3** We can use JWT or cookies to authenticate users
</details>

<details>
<summary><strong> 2.5 Performance </strong></summary>

* **2.5.1** Backend must be written for applications. We choose Python: Django.
* **2.5.2** Frontend must be written for applications. We choose React.
* **2.5.3** Database is important. We have options.
  * MongoDB
  * Mysql 
* **2.5.4** Mobile application will be written usin React Native.
</details>
