*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Manually Verify a Client Account](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Manually-Verify-a-Client-Account)*

This process is for when a client is saying that they can't log in, they haven't received a verification email, or all they see is a blank white page when they try to access the LS/IP.

This all typically happens because they haven't properly clicked on the verification link in the original email for some reason. In this instance we'll just manually verify their account for them.

1. Open Firebase and go to the Authentication section in the left sidebar
2. Search for the client's email address
3. If the client's email **doesn't** return a match, go to [Creating a Custom Client Account](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Create-a-Custom-Client-Account) page and just follow the instructions there from Step 1.
4. If the client's email does exist in Firebase Authentication, copy their User UID.
5. Open VSCode
3. Open the terminal in VSCode
4. Open the file `api/batchJobs/adminAddUser.js` in VScode
5. Comment out the `createVerifiedUser()` function call around Line 18 so it doesn't run
5. Un-comment the `updateUser()` function call around Line 20 so it *does* run
6. Paste the User UID as the first argument in the function call. It should be passed in as a string meaning it as the single quotes around it.
7. Type in the client's display name as the second argument in the function call. This should also be a string.
7. **SAVE THE FILE**. For our John Doe example, the file would look something like the below:

```javascript
// Create User
const newUser = {
  displayName: 'John Doe',
  email: 'jdoe@corviluk.com',
  emailVerified: true,
  password: 'jdoecorvil',
  team: 'corvil',
};
// createVerifiedUser(newUser);

updateUser('7LXzO2tG9WgrmZI4ZCv1vs2kJXI3','John Doe');
```

8. In the terminal copy/paste `node api/batchJobs/adminAddUser.js` and press Enter to run it
9. If you get a success message that the user was updated you can press `Control + C` in the terminal to kill the process
10. You (or the team) should now reach out to the client and ask them to revisit or reload [http://intelligence.launchsquad.com](http://intelligence.launchsquad.com) and see if that fixed their issue.