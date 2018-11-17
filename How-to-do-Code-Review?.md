# Steps Followed while reviewing a code

>1. First of all check your branch name using command:
       `git branch`
       output should be like this-
            

            ankmishra126_snapdeal_transaction_scriptcd

            master

            pulling_orders_from_Amazon

            pushing_raw_order_ES

            shopify_customerData

            shopify_order

            * shopify_transaction
'


>### Here * indicates your current branch name

>2. Switch your branch to master branch
    `git checkout master`

   _If there is any changes you have made on your previous branch if you want that changes to be updated in your_ 
_previous branch use this command `git add filename`. if you do not want to track changes of previous branch_ just use  `git stash` 

>3.Update your Local development environment with newly created branches
         `git remote update origin --prune`
          this will update your local environment with newly created branches

>4.Then checkout to that branch using command `git checkout <branch name>`


>5.Then run the desired file for testing the script and Check the output.

>6.After testing script update status on **JIRA** and comment it is working on not.

>7. Then checkout to your own development branch using command `git checkout <branch name>`