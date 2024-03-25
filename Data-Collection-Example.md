This guide provides a full walkthrough of how to perform snowball sampling from Reddit using the sampleReddit Python package. It is meant to be a usable template that you can modify to fit your specific research needs, and aims to explain things to audiences that are new to Python.

# 0. Prerequisites

There are a few things to do before you can start using this guide:

1. Create a Reddit user account. You will need to use this account to set up your Reddit API credentials.
2. Set up Reddit API credentials: Follow this [Reddit API credentials guide](https://github.com/reddit-archive/reddit/wiki/OAuth2-App-Types#script-app). After setting up your credentials, you will have a client_id, client_secret, and user_agent.
3. Ensure you have Python 3 installed. [This guide](https://realpython.com/installing-python/) has instructions for MacOS, Windows, and Linux.
4. Ensure the sampleReddit python package is installed. You can install it by running `pip install sampleReddit` in your terminal once you've installed Python.

# 1. specify file paths for your project

Choose a place on your computer where you want to save the data that you collect, and then within that directory/folder, create folders called "logs" and "data". Then, create a file called "my-reddit-sample.py" in the same directory. This file will be your own python script based on the code snippets in this guide. I recommend copying the code from this guide into your own file, and then modifying it to fit your specific research needs.

# 2. Imports

Here, we import the packages that python will be using throughout the rest of your script. `json` is a package that allows us to read and write JSON files, and `sampleReddit` is the package that we will use to interact with the Reddit API. Sample reddit is imported as `sr`, which makes it easier to reference in the rest of the script.

Note that in Python, to call a function from a package, you need to reference the package name and then the function name, separated by a period. For example, to call the `sample_reddit` function from the `sampleReddit` package, you would write `sr.sample_reddit()` because we have specified that `sr` is a reference to the sampleReddit package.

```python
import json
import sampleReddit as sr
```

# 3. Set up file paths

Next, we define some constants that will tell python where to get files from and where to save the script's outputs. In the code below, replace "/path/to/your/project/directory/" with the path to the directory where you want to save your data. After that, `OUTPUT_PATH` and `LOG_FILE_PATH` will automatically reference the `data` and `logs` folders you created in step 1.

```python
# the path to your project directory
PROJECT_PATH = "/path/to/your/project/directory/"
# the path to the directory where you want your output files to be saved
OUTPUT_PATH = f"{PROJECT_PATH}data/"
# where log files will be saved
LOG_FILE_PATH = f"{PROJECT_PATH}logs/"
```

# 4. Set up a Reddit API instance

The first interaction with the Reddit API is to set up an API instance. This is similar to a session and is done by calling the `setup_access` function from the `sampleReddit` package. This function takes your Reddit API credentials as arguments and returns an instance of the Reddit API that you can use to interact with Reddit. Use the credentials you set up in step 0.2. Note that the password and username are associated with a regular Reddit account, and must the ones you used to set up your Reddit API credentials.

```python
instance = sr.setup_access(
    client_id="your client id",
    client_secret="your client secret",
    password="your password",
    user_agent="your user agent",
    username="your Reddit username",
)
```

# 5. Set subreddit sample parameters

Here, we define a list of subreddits as initial places to seed or snowball sample from. We also specify how to filter posts within a subreddit, how far back to go, and the number of posts per subreddit to sample. The `subreddits_list` variable is a list of the names of the subreddits you want to sample. The `filter` variable specifies how to filter posts within a subreddit. It can be "top", "new", or "hot". The `time_period` variable specifies how far back to go. It can be "all", "day", "hour", "month", "week", or "year". The `n_posts` variable specifies the number of posts per subreddit to sample. Higher numbers significantly increase run time.

```python
# the names of subreddits to sample
subreddits_list = ["politics", "Republican", "democrats"]
# How to filter posts within a subreddit. Can be "top", "new", or "hot".
filter = "top"
# How far back to go. Can be "all", "day", "hour", "month", "week", or "year" .
time_period = "year"
# the number of posts per subreddit to sample. Higher numbers significantly increase run time.
n_posts = 1
```

# 6. Call the sampling function

This function takes the arguments that were defined in step 5 and returns a sampling frame and a dataframe of users. The sampling frame is a dictionary that contains three nested dictionaries:

1. A mapping of seed subreddits to the posts that were sampled from them.
2. A mapping of the posts that were sampled to the comments that were collected from them.
3. A mapping of the comments that were collected to the users who made them.

The users dataframe contains a list of users that were collected from the comments within its only column, which is called "user".

Note that this list of users will contain duplicates and a user "AutoModerator". sampleReddit has a function called `process_user_ids` that will remove duplicates and the user "AutoModerator" from the list of users.

```python
# sample the subreddits you specified in subreddits_list
sampling_frame, users_df = sr.sample_reddit(
    api_instance=instance,
    seed_subreddits=subreddits_list,
    post_filter=filter,
    time_period=time_period,
    n_posts=n_posts,
    log_file_path=LOG_FILE_PATH,
)
```

# 7. Save the sample frame and list of users

The code below will save the sampling frame as a JSON file, and the users dataframe as a CSV file. Here, the JSON file is saved with the name "sampling_frame.json" and the CSV file is saved with the name "users.csv". Both files are saved to the `data` folder that you created in step 1.

```python
# save the sampling frame
with open(f"{OUTPUT_PATH}sampling_frame.json", "w") as f:
    json.dump(sampling_frame, f, indent=2)
# save the users dataframe
users_df.to_csv(f"{OUTPUT_PATH}users.csv", index=False)
```

# 8. Collect Comments

We can now take the list of users that you just generated and collect comments made by those users. Reddit's API allows you to sample from a user's most recent comments, and you can sample up to 1,000 of them. The `get_comments` command used below saves the username of the user who made each comment, the IDs of the post and subreddit the comment was posted to, the comment's timestamp, the parent comment, and the comment's upvotes.

The code chunk below also defines two new constants: the place where "users.csv" was saved, and a path for comments to be saved to. `get_comments` incrementally saves the data it collects to the location specified in `COMMENTS_OUTPUT` as they are collected. This is helpful because collecting comments can take hours or even days to run, and incrementally saving data prevents total loss of your progress if something goes wrong (like your laptop running out of battery). Note the process of collecting comments for a single takes a few seconds, so collecting comments for a sufficiently large sample of users can take a long time.

```python
USERS_LIST = f"{PROJECT_PATH}data/user.csv"
COMMENTS_OUTPUT = f"{OUTPUT_PATH}data/comments.csv"

sr.get_comments(
    api_instance=instance,
    input_path=USERS_LIST,
    output_path=COMMENTS_OUTPUT,
    log_path=LOG_FILE_PATH,
    comment_limit=1000,
)
```

# Next Steps

Check out the [sampleReddit User Manual](https://github.com/ReedMerrill/sampleReddit/wiki/User-Manual) to learn about utilities you can use to process the data you've collected. 

A strength of sampleReddit is that alongside the easy to use functions I have outlined here, it also includes well documented lower level functions which you can use to create your own custom data collection implementations. This is useful if you are interested in samples of other types of data or if you want to use something other subreddits to seed your sample with.
