# How to Edit the Wiki Pages

## 1. Editing Online via GitHub

Editing the wiki directly on GitHub is the simplest method:

1. Go to the wiki section of this repository.
2. In the sidebar, select the page you want to edit.
3. Click the **Edit** button (pencil icon) in the upper-right corner of the page.
4. Make the necessary changes using GitHub's built-in Markdown editor.
5. Write a short commit message describing your changes.
6. Click **Save Page** to apply your changes.

This method is great for quick edits and small updates.

---

## 2. Editing Locally with VSCode and Git

If you want to work on the wiki locally, or need more advanced tools like VSCode for editing, you can follow these steps:

### Step 1: Clone the Wiki Repository

To edit the wiki locally, you first need to clone the wiki repository (note that GitHub wikis are stored in their own separate repository):

1. Open a terminal or command prompt.
2. Navigate to the directory where you want to clone the repository.
3. Run the following command:

    ```bash
    git clone https://github.com/wobc/bikelab.wiki.git
    ```



### Step 2: Open the Wiki in VSCode

1. Open VSCode.
2. In the top menu, go to **File > Open Folder**, and select the folder where you cloned the wiki repository.
3. You will now be able to see all the markdown (`.md`) files in the repository and edit them using VSCode.

### Step 3: Edit the Wiki Pages Locally

1. Find the page you want to edit in the project directory. Each page corresponds to a markdown file.
2. Make the necessary changes using VSCode's powerful Markdown editor.
3. Once done, save your changes.

### Step 4: Commit and Push Your Changes

#### Option 1: Use Git Commands in the Terminal

1. Open a terminal in VSCode or use your preferred terminal.
2. Stage the changes:

    ```bash
    git add .
    ```

3. Commit the changes with a message:

    ```bash
    git commit -m "Updated wiki page: [page-name]"
    ```

4. Push the changes to GitHub:

    ```bash
    git push origin main
    ```

#### Option 2: Use the Git Extension in VSCode

VSCode has a built-in Git extension that allows you to commit directly from the editor:

1. **Stage Changes**: Open the **Source Control** tab on the sidebar (it looks like a branch icon). You will see a list of your modified files. Click the `+` icon next to each file or use **Stage All Changes**.
2. **Commit Changes**: Once staged, write your commit message in the text box at the top of the Source Control panel and click the checkmark icon to commit.
3. **Push to GitHub**: After committing, click the **…** icon in the Source Control panel and choose **Push** to send your changes to GitHub.

This method makes it easy to manage your Git workflow directly from within VSCode without needing to use the terminal.

---

## Helpful Tips

- Always write clear and concise commit messages describing your changes.
- Make sure your local copy of the wiki is always up-to-date by running `git pull origin main` before making edits.

By using either method, you can easily keep the wiki updated and collaborate effectively with others!
