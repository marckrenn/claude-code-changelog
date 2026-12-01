Checked out your local branch '${…}'. It may not have the session's latest commits. Nothing was fetched, because origin fetches from ${…} and this session is on ${…}. To update it from origin's push address, run this in your own terminal:
  git pull --ff-only "$(git remote get-url --push origin)" refs/heads/${…}
