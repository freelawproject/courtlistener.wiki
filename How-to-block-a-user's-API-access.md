Until [#6458](https://github.com/freelawproject/courtlistener/issues/6458) is fixed, the only way to block users from the API is by doing a little code change. 

## Step one - Find the user

First, you need to get the user's username, not their email address. To find it, either: 

1. Search for their email here: https://www.courtlistener.com/admin/auth/user/

    ...Or...

2. Click the CL Acct button (or Lookup button) in Zoho: 

    <img width="506" height="435" alt="image" src="https://github.com/user-attachments/assets/843b4a7e-6c4b-4f70-959d-d5667b333977" />

Either way, the resulting page will tell you their username. Copy it to your clipboard! 


## Step two - Edit a file

You need to add their username to a file in the CourtListener code base. The file is here: 

https://github.com/freelawproject/courtlistener/blob/main/cl/settings/third_party/rest_framework.py

Click the little pencil to edit the file:

<img width="835" height="387" alt="image" src="https://github.com/user-attachments/assets/8bddf14c-7c47-40e8-b27b-9484d58538df" />

Find the `OVERRIDE_THROTTLE_RATES` dictionary to add the user and a 1 request per hour rate. In the dictionary there are a number of categories like "Unresponsive", "Sock Puppet", etc. Put their username (not their email!) under a comment that makes sense.

Make sure to get the punctuation exactly right. If it's wrong it'll look weird. For example, this line is white because it's missing a comma: 

<img width="458" height="196" alt="image" src="https://github.com/user-attachments/assets/7f98e414-0725-4810-9377-a78ee1f21c05" />

Fixed: 

<img width="458" height="196" alt="image" src="https://github.com/user-attachments/assets/0827feac-ecea-4ddb-bd38-2ab09585f492" />

Carefully add as many names there as you want, then we gotta do the Github stuff.

## Step three - Github stuff

1. Press the Commit changes... button. You'll get a pop up like this: 

<img width="1047" height="1389" alt="image" src="https://github.com/user-attachments/assets/7f01253b-753b-4852-b8e8-e2fbaae51e1a" />

2. You can tweak things here if you want, or you can just press the Propose Changes button. You've now saved your changes to a branch of CourtListener. Good. 

3. Finally, you need to ask somebody to accept your branch of changes into the main branch of CourtListener, which runs the site. To do that, you ask for your changes to be "Pulled" into the main branch. 

    The next page looks like this: 

    <img width="2659" height="1158" alt="image" src="https://github.com/user-attachments/assets/5cbfe2b3-e8ed-40df-9d5f-3283610cb6bd" />

    We're almost there. You can delete everything in the description (it's for developers mostly), or work your way through it if you feel up to it.

    Click the button to Create the Pull Request. 

4. Great. You have a proposal, but you haven't asked anybody to review it. Finally, on the right, assign it to me as a reviewer and assignee. 

    That will send me an email to review it. 

## What happens next

1. Automated tests start immediately.
2. I get that email and check out your changes. 
3. I accept your changes and approve your code into the main branch.
4. Once tests finish (they take 10-20 minutes), your approved changes will be automatically merged.
5. Finally, the code will be automatically deployed (this takes another 10 minutes or so).

Altogether, this process takes about half an hour of computer time and maybe five minutes of human time.

Next, I'll get that email and I'll go and review your 

