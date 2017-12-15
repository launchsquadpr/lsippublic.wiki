*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Add or Remove Custom Questions](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Add-or-Remove-Custom-Questions)*

This is for when you've already added a team to the LS/IP and they now want to add an additional custom question/metric or permanently remove one of their existing ones because it's no longer needed.

- [Adding a New Custom Question](#adding-a-new-custom-question)
- [Removing an Existing Custom Question](#removing-an-existing-custom-question)

---

# Adding a New Custom Question
1. You should have received an email from someone on the team with a subject line like "LS/IP New Custom Metric for `[Team Name]`". If you didn't, direct the AC/AA to [this wiki page](https://github.com/launchsquadpr/lsippublic/wiki/%5BTeam%5D-How-To-Add-a-New-Custom-Metric).
2. Open VSCode
3. Open the file `api/batchJobs/customQuestions.js`
4. Comment out `removeQuestion()` around Line 16 so it doesn't run
5. Un-comment the `addQuestion()` block so it does run
6. Update the teamName inside the `addQuestion()` function call
7. Update the metrics inside the function call object. **Remember to separate answers with a comma inside the array**
8. **SAVE THE FILE**
9. The file should now look something like this. Imagine I was adding a new custom metric to the Demo Team

```javascript
addQuestion('demo', {
   forCompetitors: false,
   model: 'publicationType',
   question: 'Publication Type',
   answers: ['Biz','Local','Tech','Trade'],
});

//removeQuestion();
```
10. Open the terminal inside VSCode
11. Copy/paste `node api/batchJobs/customQuestions.js` and press Enter
12. It should run and then say it was successfully added and it should automatically close the database connection

# Removing an Existing Custom Question
1. Open VSCode
2. Open the file `api/batchJobs/customQuestions.js`
4. Comment out the `addQuestion()` block around Lines 9 - 13 so it doesn't run
5. Un-comment the `removeQuestion()` block so it does run
6. Update the teamName inside the `removeQuestion()` function call
7. Open up Firebase to `teams/[teamName]/customQuestions` and open the custom questions array until you find the question they want to remove. You want to get the **`model`** from it.
7. Paste the `model` name from Firebase into the second argument in the `removeCustomQuestion()` function call
8. **SAVE THE FILE**
9. The file should now look something like this. Imagine I was removing the custom metric of Publication Type from the Demo Team

```javascript
// addQuestion('demo', {
//   forCompetitors: false,
//   model: 'publicationType',
//   question: 'Publication Type',
//   answers: ['Biz','Local','Tech','Trade'],
// });

removeQuestion('demo','publicationType');
```
10. Open the terminal inside VSCode
11. Copy/paste `node api/batchJobs/customQuestions.js` and press Enter
12. It should run and then say it was successfully removed and it should automatically close the database connection