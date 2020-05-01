

# DATA STRUCTURE
According to ActivityPub, Agora's data structure is organised like so on a user POD :
example https://spoggy-test.solid.community/public/agora/
in the pod public folder, an agora folder is created.
 In that agora folder, an index.ttl file is created that reference all parts of the app https://spoggy-test.solid.community/public/agora/index.ttl


- an inbox folder where the user receive notifications.
user as
- outbox
|- objects
|- activities
- following
- followers
- liked
- disliked

- user POD
- agora POD

1. [Inbox](https://github.com/scenaristeur/agora/wiki/Inbox)
2. Outbox
3. Following
4. Followers
5. Liked
6. Disliked
