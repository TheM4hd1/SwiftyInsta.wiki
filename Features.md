Currently the library supports following coverage of the following Instagram APIs:

 - ### Registration / Authorization

  <table>
    <tbody>
        <tr>
            <td><a href="#create-account">createAccount</a></td>
            <td>Registers a validated email/phone number in the system</td>
        </tr>
        <tr>
            <td><a href="#login">login</a></td>
            <td>Authorizes a user in the system based on a validated credential</td>
        </tr>
        <tr>
            <td><a href="#web-login">webLogin</a></td>
            <td>Authorizes a user from instagram login webpage by declaring an InstagramLoginWebView object.</td>
        </tr>
        <tr>
            <td><a href="#challenge-login">challengeLogin</a></td>
            <td>Verifies if challenge requires for login</td>
        </tr>
        <tr>
            <td><a href="#verify-method">verifyMethod</a></td>
            <td>Requests security code based on selected verify method(email or sms)</td>
        </tr>
        <tr>
            <td><a href="#send-verify-code">sendVerifyCode</a></td>
            <td>Sends security code and authorizes user in system</td>
        </tr>
        <tr>
            <td><a href="#logout">logout</a></td>
            <td>De-authorizes a user in the system</td>
        </tr>
    </tbody>
</table>

 - ### Profile

  <table>
    <tbody>
            <tr>
                <td><a href="#set-account-public">setAccountPublic</a></td>
                <td>Change account privacy to public</td>
            </tr>
            <tr>
                <td><a href="#set-account-private">setAccountPrivate</a></td>
                <td>Change account privacy to private</td>
            </tr>
            <tr>
                <td><a href="#set-new-password">setNewPassword</a></td>
                <td>Change account password</td>
            </tr>
            <tr>
                <td><a href="#edit-profile">editProfile</a></td>
                <td>Editing profile info like username, name, email and etc</td>
            </tr>
            <tr>
                <td><a href="#remove-profile-picture">removeProfilePicture</a></td>
                <td>Removes current profile picture</td>
            </tr>
            <tr>
                <td><a href="#upload-profile-picture">uploadProfilePicture</a></td>
                <td>Uploads new profile picture</td>
            </tr>
    </tbody>
</table>

 - ### Interacting with users

  <table>
    <tbody>
            <tr>
                <td><a href="#get-recent-activities">getRecentActivities</a></td>
                <td>Returns recent activities of logged-in user</td>
            </tr>
            <tr>
                <td><a href="#get-recent-following-activities">getRecentFollowingActivities</a></td>
                <td>Returns recent following activities for logged-in user</td>
            </tr>
            <tr>
                <td><a href="#get-user-followers">getUserFollowers</a></td>
                <td>Returns a list of followers for specific username</td>
            </tr>
            <tr>
                <td><a href="#get-user-followings">getUserFollowing</a></td>
                <td>Returns a list of followings for specific username</td>
            </tr>
            <tr>
                <td><a href="#get-friendship-status">getFriendshipStatus</a></td>
                <td>Returns the friendship status, outgoing request, incoming request between logged-in and specific user</td>
            </tr>
            <tr>
                <td><a href="#follow-user">followUser</a></td>
                <td>Sends a friendship request for specific username</td>
            </tr>
            <tr>
                <td><a href="#unfollow-user">unFollowUser</a></td>
                <td>removes the friendship between specific username</td>
            </tr>
            <tr>
                <td><a href="#block-user">block</a></td>
                <td>Blocks the specific username</td>
            </tr>
            <tr>
                <td><a href="#unblock-user">unBlock</a></td>
                <td>Unblocks the specific username</td>
            </tr>
            <tr>
                <td><a href="#get-user">getUser(username)</a></td>
                <td>Searchs for a specific username and returns a few information like userPk, profile picture and etc</td>
            </tr>
            <tr>
                <td><a href="#search-user">searchUser(username)</a></td>
                <td>Searchs for username and returns a list of related user with info</td>
            </tr>
            <tr>
                <td><a href="#get-user(userPk)">getUser(userPk)</a></td>
                <td>Returns information about a username like biography, profile picture, followers count and etc</td>
            </tr>
            <tr>
                <td><a href="#get-current-user">getCurrentUser</a></td>
                <td>Returns information for current logged-in user</td>
            </tr>
            <tr>
                <td><a href="#get-user-tags">getUserTags</a></td>
                 <td>Returns media (posts) which current user has been tagged in</td>
            </tr>
    </tbody>
</table>

 - ### Media functions

  <table>
       <tbody>
            <tr>
                <td><a href="#get-user-media">getUserMedia</a></td>
                <td>Returns the media (posts) uploaded by the current user (logged-in user)</td>
            </tr>
               <tr>
               <td><a href="#upload-video">uploadVideo</a></td>
               <td>Uploads Video from local url to user medias</td>
           </tr>
           <tr>
               <td><a href="#upload-photo">uploadPhoto</a></td>
               <td>Uploads Photo from local url to user medias</td>
           </tr>
           <tr>
                <td><a href="#upload-photo-album">uploadPhotoAlbum</a></td>
                <td>Uploads a group of photos from local urls to user medias</td>
           </tr>
           <tr>
                <td><a href="#get-media-info">getMediaInfo</a></td>
                <td>Returns information about specific media, like mediaId, caption, tagged users and etc</td>
           </tr>
           <tr>
                <td><a href="#like-media">likeMedia</a></td>
                <td>Likes the specific media</td>
           </tr>
           <tr>
                <td><a href="#unlike-media">unLikeMedia</a></td>
                <td>Unlikes the specific media</td>
           </tr>
           <tr>
                <td><a href="#delete-media">deleteMedia</a></td>
                <td>Deletes the specific media</td>
           </tr>
       </tbody>
   </table>

 - ### Interacting with Feeds(explore, timeline and etc)

 <table>
        <tbody>
             <tr>
                 <td><a href="#get-tag-feed">getTagFeed</a></td>
                 <td>Searchs and returns information for a tag name</td>
             </tr>
            <tr>
                <td><a href="#get-explore-feed">getExploreFeeds</a></td>
                <td>Returns media (posts) in user explore feed</td>
            </tr>
            <tr>
                 <td><a href="#get-user-timeline">getUserTimeLine</a></td>
                 <td>Returns media (posts) of user timeline</td>
            </tr>
        </tbody>
    </table>

 - ### Comments
 
 <table>
        <tbody>
             <tr>
                 <td><a href="#get-media-comments">getMediaComments</a></td>
                 <td>Returns comments for specific media</td>
             </tr>
            <tr>
                <td><a href="#add-comment">addComment</a></td>
                <td>Sends a comment to specific media</td>
            </tr>
            <tr>
                 <td><a href="#delete-comment">deleteComment</a></td>
                 <td>Removes the specific comment by its Id(pk)</td>
            </tr>
        </tbody>
    </table>

  - ### Direct messaging and sharing

  <table>
        <tbody>
            <tr>
                 <td><a href="#send-direct">sendDirect</a></td>
                 <td>Sends a message to person or thread</td>
            </tr>
            <tr>
                <td><a href="#get-direct-inbox">getDirectInbox</a></td>
                <td>Returns available messages in direct inbox</td>
            </tr>
            <tr>
                 <td><a href="#get-direct-thread-by-id">getDirectThreadById</a></td>
                 <td>Returns a specific thread and it contents</td>
            </tr>
            <tr>
                <td><a href="#get-recent-direct-recipients">getRecentDirectRecipients</a></td>
                <td>Returns recent recipients in direct inbox</td>
            </tr>
            <tr>
                <td><a href="#get-ranked-direct-recipients">getRankedDirectRecipients</a></td>
                <td>Returns ranked recipients in direct inbox</td>
            </tr>
        </tbody>
    </table>

- ### Stories
 
 <table>
        <tbody>
             <tr>
                 <td><a href="#get-user-story">getUserStory</a></td>
                 <td>Returns stories of a specific username</td>
             </tr>
            <tr>
                <td><a href="#get-story-feed">getStoryFeed</a></td>
                <td>Returns available stories in feed</td>
            </tr>
            <tr>
                 <td><a href="#get-user-story-reel-feed">getUserStoryReelFeed</a></td>
                 <td>Returns reel stories of a specific username</td>
            </tr>
            <tr>
                 <td><a href="#upload-photo-to-story">uploadStoryPhoto</a></td>
                 <td>Uploads a new photo story</td>
            </tr>
        </tbody>
    </table>