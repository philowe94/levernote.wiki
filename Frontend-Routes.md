# Components

* Root
  * App
    * LeftBar
    * [Main Component/s]

# Routes
## If not logged in:

* `/`
  * SplashPage
    * Navbar
* `/login`
  * LoginForm
* `/register`
  * RegistrationForm

## If logged in:
* `/notes`
  * `NotesIndexContainer`
    * `NotesIndex`
* `/notes/:noteId`
  * `NotesContainer`
    * `NotesIndex`
  * `NotesEditorContainer`
    * `NoteEditor`
* `/notebooks/`
  * `NotebooksIndexContainer`
    * `NotebooksIndex`
* `/notebooks/:notebookId`
  * `NotesContainer`
    * `NotesIndex`(Listing only notes that are part of the notebook)
  * `NotesEditorContainer`
    * `NoteEditor`
* `/tags`
  * `TagsIndex`
* `/tags/:tagId`
  * `NotesContainer`
    * `NotesIndex` (Listing only notes that are tagged by the tag with :tagId)
  * `NotesEditorContainer`
    * `NoteEditor`



