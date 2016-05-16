Please refer to the [Coding Practices](https://github.com/SneakySurgeons/Pokecalc/wiki/Coding-Practices) regarding coding standards and follow them!

## Git Workflow

### Starting to work on a new feature

First of all, check the Trello for a feature you want to work on, move the card to the `Current Sprint` list and assign yourself as a member. If someone is already working on that feature please refer to the next step ('Helping someone out on a feature')

Next, create the branch (or the fork, if you're not a core contributor) you'll be working on and an issue with the `Current Sprint` and `Feature Development` labels that will keep track of everything related to that feature, both with a descriptive name of the feature you're working on. Ideally there should be a high enough correlation between the name of the card, your branch and the issue, so others can tell they're related just by glancing at the names. For example:

* Trello card: `Need to set up a basic project structure`
* Branch: `project-structure`
* Issue: `Set up a basic project structure`

From here on you're free to work on your project and start writing code. Just remember to follow our [coding standards](https://github.com/SneakySurgeons/Pokecalc/wiki/Coding-Practices). Once you're done follow the steps in 'Finishing up a feature and merging back with the master branch' to deploy your feature.

### Helping someone out on a feature

If the feature you want to work on is already under development you can ask to join them and collaborate. You should communicate and brainstorm together to make sure you're not interfering with each other.

The person who initially started to work on the feature is the one responsible for its success and quality and thus has the last word in decisions.

### Finishing up a feature and merging back with the master branch

Once you're happy with a feature it's time to finish it up and add it to the site. Make sure you've tested your new feature thoroughly to rule out ugly bugs. **Also make sure that you wrote tests for the features you added.**

If you're confident your work belongs in production you create a pull request, asking for your branch to merge with master. Make sure you reference the issue ID you created that keeps track of the feature somewhere in the description of your pull request.

**Don't merge your branch without a pull request**.

A pull request allows for automatic tests and others to review your code before deployment. If you just changed a few irrelevant lines you can risk it and just merge the pull request yourself, but in most cases it's highly recommended for someone else to look over your changes and wait for some feedback. There are a few exceptions where it's safe and faster to push to master, for example if you just want to fix a typo or change some wording.

If you think the feature you're working on is complete you need to manually delete the branch. There's an option for it after merging your pull request.

### Brief summary

1. Look at the Trello board and pick a feature you want to work on.
2. Move the card to the `Current Sprint` list.
3. Create an issue with a name that's related to the Trello card, add the labels `Current Sprint` and `Feature Development` to it.
4. _(Make sure your local clone is up-to-date)_ Create a local branch from master with a name that's related to the Trello card.
5. Start working on the feature, go nuts!
6. Once your feature is complete push your branch to GitHub.
7. Create a pull request on GitHub, asking for your branch to merge with master. Make sure you mention the ID of the issue you created in step 3. somewhere in the description.
8. Wait for feedback or if you're really confident merge your changes yourself.
9. Clean up by deleting your branch (You can do this in the pull request discussion once you merged it), closing the issue you created in step 3. and removing its `Current Sprint` label.

Any further changes or discussions relevant to your feature should mention the issue ID from step 3. to create a structured overview
