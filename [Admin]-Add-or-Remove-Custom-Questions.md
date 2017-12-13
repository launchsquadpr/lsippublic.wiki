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
12. If it says it successfully added the question in the log you can type `Control+C` to kill the terminal process

# Removing an Existing Custom Question