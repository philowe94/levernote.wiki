# Components

* Root
  * App
    * LeftBar
    * [Main Component/s]

# Routes
## If not logged in:

* /
  * SplashPage
    * Navbar
* /login 
  * LoginForm
* /register
  * RegistrationForm

## If logged in:
* /notes
  * NotesIndex
* /notes/:noteId
  * NotesIndex
  * NoteEditor
* /notebooks/
  * NotebooksList
* /notebooks/:notebookId
  * NotebooksIndex(Listing only notes that are part of the notebook)
  * NoteEditor
* /tags
  * TagsIndex
* /tags/:tagId
  * NotesList (Listing only notes that are tagged by the tag with :tagId)
  * NoteEditor

# Modals

* Sign Up
* Register

