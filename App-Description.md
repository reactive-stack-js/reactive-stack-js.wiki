#### **This page is a WIP.**...

1.  Facebook or Google login (_or both…_)  
      
    _With JWT tokens._  
     
2.  Collection lorems  
      
    _Use_ [_casual_](https://www.npmjs.com/package/casual) _to generate random data._  
      
    _(run  `npm run data`  in the root folder)_  
      
    1.  **id** ObjectID (_not editable_)
    2.  **itemId** string (_not editable, create with_ [_uuidv4_](https://github.com/uuidjs/uuid)_, ties iterations together_)
    3.  **iteration** int (_not editable, autoincrement_)
    4.  **isLatest** boolean (_only latest iteration has true_)
    5.  **isDraft** boolean (_only one per itemId, no iteration until submited_)
    6.  **rating** int
    7.  **firstname** string
    8.  **lastname** string
    9.  **description** multiline
    10.  **createdAt** date (_not editable_)
    11.  **species** enum
        1.  _Human_
        2.  _Draenei_
        3.  _Dryad_
        4.  _Dwarf_
        5.  _Gnome_
        6.  _Worgde_
3.  Create ~1000 instances  
      
    _Reset data every hour for any deployed demo_  
     
4.  Create a listing page, to show a page of lorems data
    1.  Grid and preview sections
    2.  In grid, only show isLatest=true rows, since this is the active iteration
    3.  Create filters for all fields (_multi filter with AND_)
    4.  Allow sorting on all fields (_multi-sort optional_)
    5.  Allow page navigation (_10 items per page_)
    6.  Selected row actions:
        1.  View (_default when selected - shows item in preview_)
        2.  Edit (_opens editor page, creates draft - fully collaborative_)
        3.  History (_shows a grid with all iterations in preview, sorted by iteration desc_)
        4.  Delete
    7.  Allow user to chose:
        1.  Update rows in real-time
        2.  Update rows in user defined interval (_in minutes_)
        3.  Notify user that data has changed, but they manually update  
             
5.  Create the editor page for an item, fully collaborative
    1.  On Edit in listing, if draft exists for that item, handle it
        1.  If draft is currently being edited, send the user there
        2.  Otherwise allow the user to throw that draft away and start a new one
    2.  Save button saves the draft
    3.  Save and close saves the draft and goes back to listing
    4.  Submit saves the draft as a new iteration with isDraft=false