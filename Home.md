# Notes
## All information is available from the collection instance. Fetched as needed

    d = discogs_client.Client(UserAgent, user_token=AuthToken)
    user = d.identity()
    collection = user.collection_folders
    collection[0].releases[2].release.video

