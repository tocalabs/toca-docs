# Environment variables

Some settings need to be different on each branch: the address of the system your automation talks to, who gets the alert emails, how many times to retry. An environment variable is a datastore variable for exactly that. Its name and type go into version control like any other variable, but its value doesn't, so each branch keeps its own. So does each Toca platform you pull the workspace to.

Passwords and identities already work this way. **Text**, **Number** and **Boolean** variables can too, by ticking a box.

## Making one

Open the datastore's **Variables** tab, add a variable (or edit one you already have) and tick **Environment variable**.

![Add variable dialog with Environment variable ticked](/src/assets/environment_variables/add_variable.png)

Environment variables have a tick in the **Environment Variable** column:

![Variables list with the Environment Variable column](/src/assets/environment_variables/variables_list.png)

If you untick it, the value goes back into version control with everything else.

## Setting values

When you create a branch, Toca asks for its values straight away, filled in from the branch you started from. Change any that should be different on the new branch and select **Save**.

![Environment variables dialog on a new branch](/src/assets/environment_variables/new_branch.png)

Not ready yet? Select **Set later**. The workspace home page then says how many are unset, and **Set values** brings the dialog back:

![Workspace home page saying three environment variables are unset](/src/assets/environment_variables/unset_warning.png)

Here every field starts unset. Type values into the ones you want and leave the rest ticked to set later.

![Setting values, with one left unset](/src/assets/environment_variables/set_values.png)

You can also change a value whenever you like by editing the variable in its datastore. That only changes it on the branch you're on. A variable that's unset has no value at all, so set them before you run anything on a new branch.

## Merging

Values aren't merged like the rest of the branch. If the branch you're merging in has a different value, or the target hasn't got one yet, the merge asks which to keep. Each field offers both branches' values, tagged with the branch they come from, or you can type your own. A variable that already has a value on the target keeps it unless you pick the other one.

![Choosing environment variable values while merging](/src/assets/environment_variables/merge.png)

## Pulling from a remote repository

Remote repositories don't hold the values either. When you pull, the variables you already have keep their values and new ones arrive unset, so Toca asks for them. The same happens when you create a workspace from a remote repository on another platform.

## Data transfer, export and import

- **Data transfer** has a step for each datastore where you pick which value each environment variable keeps.
- **Data export** asks which environment variables to include. The values are saved in the export as plain text, so keep it somewhere safe.
- **Data Import** can fill in environment variables that already exist on the branch with the same name and type. For each one, keep the branch's value, take the one from the export or type your own.

## Passwords and identities

Passwords and identities are always environment variables, so they don't have the box. Their values are never shown, so:

- a new branch gets a copy of them, and you aren't asked;
- a merge only asks about one when the target branch has no value for it;
- **Data transfer** can copy them between branches;
- they're never exported;
- after a pull, you type passwords in and connect identities when Toca asks.
