## Working with SVG Icons

1. You'll need node/npm and grunt installed and a local dev environment like MAMP running. 
1. Download/clone the repo
1. CD into the root directory
1. Type npm install
1. Type grunt
1. After everything's done running, you'll see a build folder in the project folder. That's where you'll set up Wordpress. Point a domain to the build folder and finish the local install.
1. Log in to see the svg icons everywhere.
1. Changes should be made to the /src directory, not the /build directory. If you run grunt watch, your changes will be immediately pushed to the build directory.

## Displaying the new SVG Icons

We'll use a new PHP function to display the SVG code, so that we can update the attributes as needed. You can use this by dropping the following code where you want an icon to display (in this case, the down arrow):

`<?php echo wp_icon( 'dashicons-arrow-down' ); ?>`

If the icon should have a title (for screen readers), you can also pass that in like this:

`<?php echo wp_icon( 'dashicons-plus', array( 'title' => __( 'Add Item' ) ) ); ?>`

The function returns a string, you can add it to an existing string, or echo it directly. You don't need to escape this, or translate it. The title should be translated (as above).

If this function doesn't fit your use, open a ticket so we can discuss updating it - eventually this should be the only way to use dashicons, so we want to make sure it's flexible enough for everyone.

## Using GitHub

1. Fork (top right button) this repository into your own GitHub account, and pull _that_ down to your computer ([step-by-step screenshots using the github app](https://github.com/ryelle/WordPress/wiki/Making-a-PR-with-the-GitHub-App#forking-the-repo))
2. Check out the `add/dashicons-svg` branch
3. Create a branch off `add/dashicons-svg`, and make your changes to that new branch ([step-by-step screenshots using the github app](https://github.com/ryelle/WordPress/wiki/Making-a-PR-with-the-GitHub-App#making-a-branch))
4. Commit in small batches ([step-by-step screenshots using the github app](https://github.com/ryelle/WordPress/wiki/Making-a-PR-with-the-GitHub-App#making-a-change-to-your-branch))
5. When you have something ready to share, create a PR by visiting [this repo & clicking "New Pull Request"](https://github.com/ryelle/WordPress/compare) ([step-by-step screenshots using the github app](https://github.com/ryelle/WordPress/wiki/Making-a-PR-with-the-GitHub-App#create-a-pr))
6. Select your branch from the options, and review the diff it generates
7. It should include your commits & the files you've updated. If there are any other changes, you might be comparing against the wrong branch. The "base" should be `add/dashicons-svg`.
8. Submit your PR! 🎉 
9. We'll review it & merge it in.

To create another branch and PR, follow steps 2-8 (use `git pull` to update `add/dashicons-svg` after step 2). ([step-by-step screenshots using the github app](
https://github.com/ryelle/WordPress/wiki/Making-a-PR-with-the-GitHub-App#creating-a-new-branch))

### Tips

- Smaller changesets are much easier to review, so stick to only a few changes at a time. It's easier to review 10 PRs with small changes than 1 with everything at once.
- Don't stress about good commit messages for tiny changes, use your PR write-up to explain anything that might not be clear
- Files that are accidentally committed can be removed before merge, but try to not commit the `.tmp/*` files.