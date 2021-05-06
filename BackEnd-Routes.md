# HTML

* `GET / StaticPagesController#root`

# API

## users

* `POST /api/users` creates a new user
* `PATCH /api/users` updates an existing user

## session

* `POST /api/session` logs in a user, returning the users information
* `DELETE /api/session` logs out a user

## notes

* `GET /api/notes` gets all of the current users notes
* `GET /api/notes/:noteId` gets a specific current user's note
* `POST /api/notes` adds a note to the current users notes
* `PATCH /api/notes/:noteId` edits a current users note
* `DELETE /api/notes/:noteId` deletes a current users note

## notebooks

* `GET /api/notebooks` gets all of the current users notebooks
* `GET /api/notebooks/:notebookId` gets a specific current user's notebook
* `GET /api/notebooks/:notebookId/notes` gets all the notes inside the notebook
* `POST /api/notebooks` adds a notebook to the current users notebooks
* `PATCH /api/notebooks/:notebookId` edits a current users notebook
* `DELETE /api/notebooks/:notebookId` deletes a current users notebook

## tags


* `GET /api/tags` gets all of the current users notes
* `GET /api/tags/:tagId` gets a specific current user's tag
* `GET /api/tags/:tagId/notes` gets all the notes with the given tag
* `POST /api/tags` adds a tagto the current users tag
* `PATCH /api/tags/:noteId` edits a current users tag
* `DELETE /api/tags/:noteId` deletes a current users tag
