Welcome to the Simple-DevOps-Project-from-udemy wiki!


This will come back in previous lecture, we have seen how to integrate GitHub with the Jenkins.

Now we are going to create a new Jenkins job to pull the code from the GitHub.

OK.

My code is available on GitHub.

My account is where Ankle's and Helloworld.

So for that, we should create a new item.

Job NIM, a gun pull quote from GitHub.

And it is a freestyle project and working next to a description, I'm giving description same as job

name.

And the next thing, if you scroll down, Suskauer management, if you see here earlier, we were having

only non-action after installing and configuring our GitHub plugin.

Now we could able to see the gate option.

So let us select the git.

And here we should provide our GitHub repository.

Now this is our source code that is Helloworld.

And to get to you, Warren, you can go to the code and we should choose St-Pierre's over here and take

the repository Waddle and do it over here.

Same thing you can do, but I would recommend you to clone this repository onto your account.

For that, you need to log into your account and click on the for comment.

I will show you how exactly you need to do.

This is my way.

Angle's account and I will log into my other account and I have logged into my other account.

That is a reality.

Now onto this account, I would like to get that repository for that simply.

You need to take the you wall of the Way Ankle's repository and go back to your account and just knew

that you were all over here and you can see here.

I got the full caption way because this repository is worn by Rankins, and I should get it into my

account so far that it just click on talk and it is asking that to which account you would like to put

because I have one more account called Galaxy Technologies.

Let it be known to a rarity.

OK.

And it is falling from the ankles.

Hello, world.

And it comes to a rowdy hello world.

OK, so now you can see the same code over here and I can even take this water, which is in my personal

account and I can use in that Jenkins job.

OK, you should do the same thing over here now.

Next thing credentials, usually you should provide credentials in case if it is a private repository,

it is a public repository.

There is no credentials, necessity.

And how do you know?

You can see here this is public.

OK, so no need to provide credentials.

And another thing to do because we are just pooling our source code onto our system.

We are not yet building because appropriate build configuration.

So we haven't done so.

Uplay and say it.

Alright, now what happened?

I have created a new Jenkins job just to pull the cord and let's build this one.

I'm trying to build this job.

And it has blown the repository and successful.

And let's click on this one.

If you see the output over here, building and workspace and cloning the remote repository and cloning

this repository, OK?

And overall, the cloning successful.

And this could be the commitment, says I.

Into the latest commit, Mrs Allred.

However, job is successful and it successfully cloned on daughter Jenkin server.

So it is.

Cloning means our code should be somewhere existing in our GitHub, right?

That is where workspace comes into the picture.

Whenever Jenkins to do any build activity, is it to do under workspace?

So what is the workspace location?

You can clearly see that VAR Lib Jenkins workspace under workspace.

It's created with our Jenkins job name one folder.

That is where it is doing the code clone.

OK, let's go to this location in our Jenkins Harvard and see.

So let's go back to our Jenkins server and clear the screen.

pWt, I'm on the road, I'm jumping on to Madlib Jenkins workspace, adults, I will just go to workspace

and if I do well, you can see this in Hello World, a job that is previous job and this is one code

from GitHub that is another job.

OK, let me go inside to pull code from GitHub only a little.

If I do, I could see the same content, whatever is there in my GitHub repository.

If I go here and if I see whatever content you can see, some content is available on our GitHub repository.

So what I am trying to say is by default, Jenkins is going to store all the build related information

under VAR Lib Jenkins workspace.

Alright.

That's all for this lecture.

In next lecture, we are going to see how we can build discord.
