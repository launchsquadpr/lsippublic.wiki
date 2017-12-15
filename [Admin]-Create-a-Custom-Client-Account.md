*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Create a Custom Client Account](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Create-a-Custom-Client-Account)*

This process is for when a team needs to give access to multiple people that don't have the same email format as what their client's set email format is. To check a team's set client email go to Firebase path `teams/[Team Key]/clientEmail`.

For example, Corvil's client email format is `@corvil.com`, but they also want to give access to John Doe from their UK office whose email ends in `@corviluk.com`. Here's how you'd create an account for John Doe.

1. Open VSCode
2. Open the terminal in VSCode
3. Open the file `api/batchJobs/adminAddUser.js` in VScode
4. Comment out the `updateUser()` function call around Line 20 so it doesn't run
5. Un-comment the `createVerifiedUser()` function call around Line 18 so it *does* run
6. Update the data inside the `newUser` object on Lines 12 - 16 with the information for this client.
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
createVerifiedUser(newUser);

// updateUser('uid','displayName');
```

8. In the terminal copy/paste `api/batchJobs/adminAddUser.js` and press Enter to run it
9. If you get a success message that the user was added you can press `Control + C` in the terminal to kill the process
10. As a final step, I like to open [http://intelligence.launchsquad.com](http://intelligence.launchsquad.com) in an incognito window and login with the credentials I just created to make sure it can log in successfully and displays the correct team for the user.