# Changelog

## 0.4.25

### 360Crafter in Greek

The app is now available in Greek too. Choose Ελληνικά under App language in User preferences.

## 0.4.24

### 360Crafter in your language

The app is now available in Dutch, German, Spanish, French, Italian, Brazilian Portuguese and Polish.

- Choose your language in User preferences, or on the first screens after installing
- English stays the default, whatever language your computer uses
- New presets, links and library components get a name in your language, and what you already made keeps its name
- Your tours keep their own languages
- These release notes are translated too

### Fixes

- The Import menu in the CMS is easier to read

## 0.4.23

### Connect a 3D model to your CMS

Turn numbered objects into CMS records, or match them to a table you already have by their number.

- Add or import, then 3D objects
- Pick a color under CMS Fields in the color picker, so each object follows its own record
- Use a record in an action, such as \[object.url\] to open each object's own page
- The names in your model decide what is linked, so keep them the same between exports

### Style and link objects in 3D models

Select a part of a 3D model and give it its own design and actions, just like a hotspot.

- Color, opacity, hover and shadows, on one object or many at once
- Presets shared by all the objects that use them
- Actions on click, double click and hover, in an object or in a preset
- Command or Ctrl click and Shift click to select several, in the Object Menu or the 3D view
- Cmd+Z takes design changes back

### Replace a 3D model

Right-click a 3D scene and choose Replace to load an updated model.

- See which objects would lose their settings or CMS links before anything changes
- Hotspots and the start view stay in place when the model's size changes
- Both models are kept in Version History
- Triangle, mesh and material counts are shown when you replace a model, with a warning after importing a heavy one

### Find your way in large 3D models (improved)

- The Object Menu opens quickly, also with thousands of parts
- Cmd+F searches objects, and Enter selects every match
- Arrow keys move through the tree and open or close groups
- Focus Camera frames the object from above

### Fixes

- Objects no longer flash a highlight while you look around a model
- Hotspots on 3D models stay visible until the model covers their whole label
- Clicking a hotspot in the Hotspot Tree no longer moves the camera under the model
- Moving or resizing a hotspot on a 3D model can be undone
- You can paste into the cells of your own CMS tables, into many rows at once

## 0.4.22

### Brand is now part of Variables (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.22/image.png)

Your logo, colors, contact details and the other values you set once for a craftspace are now on one Variables page, for a craftspace and for each project.

- Grouped as Colors, Images, Text, Links, Icons and Numbers
- Add your own texts, links and images, with suggestions such as Tagline, Opening hours, Watermark or Secondary
- A Favicon next to the Logo becomes the craftspace icon and the default favicon of your exported tours
- Pick the icon library (Lucide or Remix Icon) for a craftspace, or for one project
- In a project, All, Project and Craftspace show where each value comes from, and × goes back to the craftspace's value
- The Brand page and the Brand section in Project settings are gone

### One list for variables in text (improved)

Typing \[ now offers var for everything on the Variables page, including your company name, website, email, phone, social links and logo.

- Each variable shows its name and value on one line, grouped like the Variables page, with a swatch for colors
- Type any part of a name to find it, such as \[comp for Company name
- In text, Text and Links come first and fonts are left out
- \[brand.name\] and the other brand tokens are now \[var.company\_name\], \[var.website\] and so on. Text that still uses a brand token shows it as written, so replace it, or add the template again from the Library

### Fixes

- The circle number is no longer built in. Add it from New number when you need it; shapes that already use it stay round
- New color, New icon and New number are now small buttons like New link

## 0.4.21

### Connections (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.21/image.png)

Everything a craftspace connects to is now on one Connections page: what you use on top, and the rest listed by kind with a Connect button.

- It replaces the Credentials and MCP pages
- Each connection explains its setup in steps, including which permissions an Airtable token needs
- Baserow and Google Sheets are marked Per project, because their tables are linked inside a project instead of on a craftspace level.

### Walk navigation arrows (experimental)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.21/image-3.png)

Add arrows to your skin that point toward the places you can walk to and turn with the view.

- Add them from the Library or from Project settings under Walk navigation
- A new Show X marks option controls the marks on the floor

### ChatGPT and several AI apps

![](https://360creators.github.io/360crafter-releases/assets/v0.4.21/image-2.png)

Inside the craftspace Connections page, click Add to ChatGPT and 360Crafter sets itself up in the ChatGPT desktop app and restarts it. Claude, ChatGPT and other MCP apps can now be connected at the same time.

### One Umami setup for all projects

Set up Umami once on the Connections page and every project is measured from its next export. Switch off the projects you want to leave out. A project with its own Analytics setup keeps it.

### Fixes

- Text that an imported tour stored as a picture now shows instead of an empty box
- Imported tours keep their Tiny Planet opening
- Publish to Google Street View moved into the Export panel

## 0.4.20

### Brand

![](https://360creators.github.io/360crafter-releases/assets/v0.4.20/image.png)

Fill in your logo, company name, color, contact details and social links once, and use them in every project of a craftspace.

- Find it on the new Brand page next to Variables, or from the top of the skin Library
- Templates take your logo, links and color, and follow when you change them
- A button or logo with nothing filled in is left out of the tour
- An Open URL action can pick your website, email, phone or a social link
- A project can override any field under Settings
- The craftspace icon moved here from craftspace Settings

### Ready-made skin templates

![](https://360creators.github.io/360crafter-releases/assets/v0.4.20/image-2.png)

The Library now has previews and new templates: scene menu, floorplan panel, welcome card, info side panel, contact card, social links, language switcher, audio guide button, gallery popup, product cards and call-to-action bar.

- They use your brand color once you set one
- The scene menu connects to your Scenes table and its button shows whether it is open

### More hotspot animations

![](https://360creators.github.io/360crafter-releases/assets/v0.4.20/image-3.png)

Ripple, Bounce, Float, Breathe, Wiggle and Shine join Pulse and Glow. Hover an effect in the list to see it on your hotspot.

### Find a setting with Cmd+F (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.20/image-4.png)

On any Design tab, press Cmd+F (Ctrl+F on Windows) and type a label such as "background" to show only the matching settings. Press Escape to see everything again.

### Easier text variables (improved)

The list that opens when you type \[ is shorter and clearer.

- Each table has an icon, and group, target and the lines of a text open from inside their parent
- Open URL only offers things that can be opened
- Text fields no longer offer images and other files

### Simpler position and North (improved)

- Skin position is two fields. Click the arrow in a field to measure from the other side
- The North line only shows while you work on the North settings
- The update window shows the size of the download

### Fixes

- Text typed into a skin element with a preset no longer disappears
- Rounding of separate corners works again on skin elements
- Feather follows the rounded corners of a hotspot
- A sideways menu scrolls with the mouse wheel instead of zooming
- Hotspots no longer get stuck while dragging to the edge of the view
- Unlinking a preset now sticks
- Blue labels only appear for choices you made yourself
- Dragging a number such as a stroke offset is smooth and saves the final value
- Properties in the scene menu opens the scene settings
- An old "Failed to load panorama" message no longer stays on screen
- Export and publish create missing panorama tiles, so "Regenerate tiles" is gone
- A project color named "primary" no longer changes the editor's own buttons

## 0.4.19

### Preset and local actions together (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.19/image-2.png)

The Actions tab now shows an item's own actions and its presets' actions in one list, and they can all run together. This works on hotspots, skin elements and scenes.

- Actions from a preset are tagged with the preset's name, in blue while you edit that preset
- New projects run them together. Existing projects that would behave differently ask you first, and you can switch under Project Settings, Actions
- The add button under a trigger now says which kind of action it adds
- Lists now use the same preset's actions as the rest of the skin
- Editing a preset's actions no longer removes the element's own actions

### Bring in published tours

![](https://360creators.github.io/360crafter-releases/assets/v0.4.19/image.png)

Import from has a new choice, Exported tour. Pick a published tour's index.html or index.htm to turn it back into a project, for when the original is gone.

- A 360Crafter tour comes back with its panoramas, hotspots, skin and CMS tables, along with any tours exported with it
- Published tours from other tour software import too, with a review of what comes across
- The arrow next to New Project opens the import choices
- Imported tours keep flat video hotspots and text shadows, and links that led to a 360° video now go to the panorama after it

### Skin popups and text

- Indent body text with the new toolbar buttons or Tab
- Gallery arrows, zoom and video buttons no longer trigger the click action of the box around them
- A box's click area is now called Anywhere inside or Background only, and new popups start with Background only
- A click or hover action that can't run because Mouse Events is off now says so
- Click is now the first choice when adding an action

### Layout fixes (check your existing tours)

Elements placed from the right or bottom of a box with padding now stay inside that padding, the same as elements placed from the left or top. In existing tours they can move inward.

- Images, videos, embeds and PDFs now follow the box's padding and their own margin
- Lists and items in a list can be placed from the right or bottom
- Resizing with the handles no longer jumps inside a padded box
- An empty line is no longer forced under a heading or list at the end of a text

### Columns and image galleries in the CMS

- Select one or more column headers (Cmd-click or Shift-click) to hide or delete them together, and undo a delete with Cmd+Z
- Linked Scene can now be hidden
- Drag the images in a gallery cell to change their order, and click one to see it large
- Pick a CMS image field from the Image File menu to show all of its pictures as a gallery
- Pasting into a long text field keeps list numbers, bullets and paragraph gaps

## 0.4.18

### Walk navigation (experimental)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.18/image.png)

Move through a tour like in Google Street View. A disc with an arrow follows the mouse across the floor, and a click slides to the next panorama. Turn it on under User preferences, Experimental, then in Project settings under Navigation.

- An X marks where the next panorama is, for arrows placed below eye level
- Navigation hotspots are hidden, and you can show all of them or one at a time
- Choose the arrow color, disc color and size

### Street View import fixes

- Imported arrows now sit on the floor, at the distance to the next panorama
- Changing a panorama's north direction keeps the height of its arrows
- Importing a photo without a usable direction no longer breaks the panorama panel

## 0.4.17

### Publish to Google Street View (experimental)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.17/image.png)

Put your 360 panoramas on Google Maps and link them to a business. Turn it on under User preferences, Experimental. You connect it with your own free Google Cloud project, and Google asks you to sign in again every 7 days.

- Place panoramas on a map, set their direction and floor, and get arrows from your navigation hotspots
- See your photos with their views, and download or remove them
- Import a tour from Street View as a new project, with its arrows

## 0.4.16

### Do more with AI assistants

AI assistants connected over MCP can now work on much more of your project, always the one you have open.

- Add, rename and reorder scenes, set default views and north, and write accessibility text
- Set what hotspots say and do, their hover and phone styles, and copy them to other scenes
- Test a hotspot in Preview and check the tour for loose ends
- Create and update CMS tables, connect a Google Sheet or Baserow view, and add CMS lists to the skin
- Work with assets, project variables, floorplan and map pins, and project settings
- Ask how something works, and have the assistant point at it on screen

Claude Desktop also offers ready-made requests, such as Check my tour and Link my scenes. If you connected Claude Desktop before, connect it again to get them.

### Simpler MCP permissions

Set a whole group of commands to Allowed, Ask or Off, or open a group to set them one by one. Turning MCP access on asks you to confirm that what the assistant reads and sees is sent to the company behind it. One assistant connects at a time, and the screen shows which one. Turning access off and on again puts every setting back to its default.

### Small changes

- The account menu shows the app version
- The Analytics settings remind you to mention Umami in your privacy policy

## 0.4.15

### Signed Windows installers

Windows installers are now signed by 360Creators, so Windows shows a verified publisher instead of "Unknown publisher".

## 0.4.14

### Guide (experimental)

![](https://360creators.github.io/360crafter-releases/assets/v0.4.14/image.png)

Guide turns a tour into a story told with the camera. Under the viewer, a timeline lines up shots: each one a scene and a view, held for a few seconds or until the visitor presses Next. Between shots the camera moves, cuts, fades, slides or walks to the next scene. Turn it on under User preferences, Experimental features, Guide.

Press Record to make a take. Explore records the camera as you look around in Preview and turns it into shots. Narrate plays the guide while you talk over it. A take can hold your voice, your webcam and the mouse pointer, and each can be switched on or off afterwards. The recordings are listed in Assets.

Pick a video format (16:9, 1:1, 4:5 or 9:16) and the viewer takes that shape, so you see the frame the video will have. Export video saves the guide as an MP4 with your voice. On the free plan it carries a Made with 360Crafter badge.

- Several guides per project, for different audiences, one of which can start when the tour opens
- A skin Video set to Guide camera shows the webcam, styled like any skin element
- Guide actions for buttons and hotspots: Start, Play or pause, Previous, Next and Exit
- Imported tours with an auto-pilot come in as a guide
- Undo, redo, Shift-click to select several shots, and Space to play from the mouse

### License terms before you update

When an update comes with a new license agreement, 360Crafter now shows it before anything downloads. Accept it to update, or keep the version you have. Nothing changes until you agree.

## 0.4.13

### PDF fields

CMS tables can now have PDF columns, next to Image, Audio and Video. Upload or drop a PDF into a cell. The cell shows the top of its first page, and a click opens the whole document.

A skin PDF reader can show a CMS PDF. Type a token like \[reports.report\_file\] in its PDF file and choose Use CMS field.

Airtable attachment fields that hold PDFs come in as PDF fields, with the files copied into the project. A field that came in as text before now turns into a PDF field on its next Sync.

### Fixes

- While Airtable files are copied, which file it's on and how much has come down show on a line of their own.
- Image, audio, video and PDF cells synced from Airtable stay blank when they have no file.

## 0.4.12

### Imported tours keep their SkinCMS data

Importing a tour that uses SkinCMS now connects the same Airtable tables in the CMS, kept in sync. Hotspots and buttons that opened a record show their card with that record, so titles, descriptions, badges and colors come from Airtable again.

If the craftspace's Airtable token can't read the base, the import asks for one with the data.records:read and schema.bases:read scopes.

### Image galleries

An image can show several pictures. Add more in its new Gallery section, or set its Image File to a CMS image field that holds several images. Visitors page through them with arrows, dots or a swipe, and Loop decides whether the last picture leads back to the first. Each can be switched off.

The new Image gallery action turns a gallery from a skin button or a hotspot: pick Next or Previous and the image it turns.

### Several images in one CMS field

An Image field can hold several images. Turn on Allow multiple images when you add it, or Multiple images when you edit it. Add pictures with Add or by dropping several files on the cell, and remove one with its ×. Airtable attachment fields with more than one picture now keep all of them.

### Lock hotspots

A locked hotspot stays where it is. In the editor it can't be dragged, resized or rotated, and clicks pass through it to whatever is behind, so a large image over the scene no longer gets in the way. Visitors never notice.

Hover a row in the hotspot list and click the lock next to the eye. Locked rows keep showing it. To lock several at once, select them and choose Lock in the right-click menu.

### Match any filter

The filters of Show or hide hotspots can now match All, as before, or Any. With Any, one action shows or hides every hotspot that has one of several presets.

### Video fields

CMS tables can now have Video columns, next to Image and Audio. Upload or drop an MP4, WebM or MOV file into a cell, and a skin video plays it from a token like \[hotspot.video\].

Airtable attachment fields that hold videos come in as Video fields, with the files copied into the project.

Click a video cell to play the clip.

### Show skin with a record

Show or hide skin can open a CMS record as it shows a component.

### Credentials Page

Each craftspace has a Credentials page. It shows the Airtable token by its ID, lists the tables that use it, and lets you change or remove it.

### Fixes

- Showing or hiding hotspots no longer makes the view zoom in and out for a moment.
- Copying Airtable files shows which file it's on and how much has come down, and tries a dropped download again.

## 0.4.11

### Behind the scenes (improved)

Nothing changes in the app in this version. It changes how releases are prepared: a new version is only published after it has been checked and confirmed.

## 0.4.10

### Partial panoramas

A panorama no longer has to cover the whole sphere. Set the HFOV of a 180° shot or a wide strip in the panorama's settings, and it shows at its real shape instead of stretched all the way around. The rest of the sphere stays black and the camera stays on the image.

Imported tours keep a partial panorama's span, and projected images on it land on the right pixels.

### More of an imported tour comes along (improved)

Importing a 3DVista project now brings every hotspot with its icon, not only the ones that open a scene. What a hotspot does comes along wherever 360Crafter can do the same:

- Links open their web page, on hotspots and skin buttons
- Popups with a web page, photo or video, and custom windows, become skin popups
- Hover effects show and hide other hotspots
- Hotspots that open or close part of the skin keep doing so

The import summary names anything that still can't come along, such as scripts.

## 0.4.9

### Projected images

A projected image is a piece of the panorama, edited and laid back exactly where it was cut from. Use it to show a room with other furniture, another floor or a new wall color.

Click Projected Image in the hotspot bar, then drag over the area you want. 360Crafter saves the crop as a PNG and opens its folder. Edit it in any image editor and drop it back on the panorama: it lands on the same pixels, no lining up needed. If the file was renamed, 360Crafter finds its place by looking for it in the panorama.

Each crop starts a group whose first image, Original, is the panorama as it is, so a spot can always switch back. Add more versions with the image button on the group's row, or by dropping files on it. A projected image can be moved but not resized, and the arrow keys nudge it one panorama pixel at a time (ten with Shift).

### Groups that show one at a time

Groups have two new switches. Only one visible shows one of the group's hotspots at a time: showing one, from an action or the eye in the list, hides the others. Next on click lets visitors click the shown hotspot to switch to the next one, looping back to the first.

### Virtual staging through MCP

AI assistants connected through MCP can crop a panorama, add new versions of a crop, and choose which version a group shows.

## 0.4.8

### Behind-the-scenes optimizations (improved)

We reorganized parts of 360Crafter behind the scenes. Nothing changes in how you work, but it makes the app easier to keep fast and reliable in future updates.

### Fixes

- Embeds in the skin open only addresses that start with https://, like embed hotspots already do.

## 0.4.7

### Clip intros

A scene's Intro can now be a clip: a short video that ends inside the scene's own 360 panorama. The clip leaves the panorama out and fills it in from the scene as it plays, so one clip can open any tour. Hotspots appear inside the panorama as the clip reaches it, and fade in once they are ready.

Choose Clip under the scene's Intro and import a .crafterclip file. In an exported tour, the clip starts as soon as the page opens, before the rest of the tour has loaded.

### Load screens show right away

In exported tours, the load screen now appears as soon as the page opens, instead of after the viewer has loaded.

### Linked tours need a place to go

Export and publish now wait until every tour this one links to is either included in the export or has an address where it's hosted. The tour's row in the Export panel says what is missing, so links never open nothing.

### Fixes

- Publishing to production no longer fails with "Export ZIP is missing media files" when an included linked tour has a video on its load screen.
- Margins of items in a flex or grid box, and side paddings of text, apply as soon as the tour opens, not only after an edit.

## 0.4.6

### Behind-the-scenes optimizations (improved)

We reorganized parts of 360Crafter behind the scenes. Nothing changes in how you work, but it makes the app easier to keep fast and reliable in future updates.

### Fixes

- Right-clicking hotspots in the view shows the same menu as the hotspot list, so Group, Change Hotspot Type and the Custom Style submenus open again, and Copy, Paste and Link to Panoramas are there too.
- Renaming several hotspots at once starts from the names the list shows, so a text hotspot keeps its text in its new name.

## 0.4.5

### Free up space

Settings, Snapshots, Free up space finds media files a project no longer uses and deletes them, including the originals of compressed videos and optimized images. Files that only old snapshots still use are listed with those snapshots, so you can delete them and free that space too.

Compressing a video or optimizing an image no longer asks you to keep the result. You can switch back to the original until you free up space.

### Snapshots bring back the whole project (improved)

Restoring a snapshot now also brings back scene images you replaced since, and scenes you deleted. Scenes added after the snapshot move to the trash, and restoring the snapshot saved just before brings them back.

Backup with media is now called Save Project ZIP. It makes a copy of the project to take elsewhere, while snapshots stay inside 360Crafter.

### Behind-the-scenes optimizations (improved)

We reorganized parts of 360Crafter behind the scenes. Nothing changes in how you work, but it makes the app easier to keep fast and reliable in future updates.

### Fixes

- Restoring a snapshot works again: its confirmation now shows on top of Settings instead of behind it.
- Restoring a snapshot also restores the skin in the open editor.
- The first click when drawing a polygon sets its first point again, also right after you moved a hotspot or dragged out a new one.
- The editor no longer shows color variables from a project opened earlier, so it shows the same colors as the published tour.
- Moving a project to another craftspace names the craftspace variables it uses that are missing there, and copies them along.

## 0.4.4

### Behind-the-scenes optimizations (improved)

We reorganized parts of 360Crafter behind the scenes. Nothing changes in how you work, but it makes the app easier to keep fast and reliable in future updates.

## 0.4.3

### Faster republishing (improved)

Publishing a tour again only uploads files that changed. After a settings change, only the tour's pages and data go up again, not every image, video and script.

### Behind-the-scenes optimizations (improved)

We reorganized parts of 360Crafter behind the scenes. Nothing changes in how you work, but it makes the app easier to keep fast and reliable in future updates.

### Fixes

- Pressing Enter while editing a surface now finishes it, instead of adding a new surface.
- Exported and published tours no longer go black on scenes with a zoomable image, map, 3D model or PDF.
- Placing a return hotspot after dropping a panorama no longer stays on "Loading target panorama…".
- Cmd-Z removes the last point while drawing a polygon.
- The Show HTML elements option is gone from the accessibility settings, so tours no longer show element labels such as `<div>` over their content.
- Masks work on icon, text and embed hotspots: clicks on the hotspot add points, and the cut-out shows on embeds.
- Clicking outside a hotspot while editing its mask finishes the mask and deselects the hotspot.

## 0.4.2

### Published tours start even sooner (improved)

A published tour starts loading its first scene the moment the page opens, while the player is still downloading. The player is about 400 KB smaller: 3D models, collection lists, PDFs and zoomable images load only in tours that have them. Every page of a tour shares one stylesheet, which browsers keep.

### Lighter tour data (improved)

Uploaded fonts, image icons and images in hotspot styles go out as separate files. A tour no longer downloads them before it appears, an icon used by many hotspots is downloaded once, and a font loads only where text uses it.

### Live tables don't hold the tour back (improved)

Tables kept in sync with a Google Sheet, Baserow or Airtable now load in the background. The tour starts with the exported rows and switches to the live ones when they arrive.

## 0.4.1

### Published tours load much faster (improved)

A published tour now downloads a fraction of what it used to before it appears. Images pasted into hotspots go out as separate files instead of inside the tour data, maps and other optional parts load only when a tour uses them, and a tour carries only the icons it uses. The viewer is cached by browsers and the CDN, so returning visitors start right away, and tour pages refresh within 3 minutes of a new publish.

### Smoother moves between linked tours (improved)

Following a link to another tour keeps the current tour on screen while the next one loads, instead of flashing black. Linked tours included in an export share one viewer, so moving between them is quicker and the export is smaller.

### Compress videos

Video hotspots get Light, Balanced and Strong in the Video File menu, with the size each one gives. Compressing happens in the app, and you can go back to the original or keep the compressed video, just like optimizing images. Switching back to a level you already made is instant.

### Smaller fixes (fixed)

- Exports no longer include the originals of optimized images.
- Favicon and social image uploads in the publish panel work again.
- The image optimize menu no longer flickers while you point at a level.
- Production shows as published right after publishing.

## 0.3.17

### Go To can keep the current version

A Go To action can now prefer the scene's version you are on, such as the same date in a construction log or night instead of day. Choose "+ prefer a version" at the end of the action. 360Crafter finds the versions from your Scenes fields, and with dates it picks the closest earlier one when there is no exact match. Navigation buttons stay highlighted on every version of their scene.

### License window

A license now works on up to 3 devices. When you activate a fourth, the License window lets you choose one to remove. If you pay in installments, it also shows how many payments you have made.

## 0.3.16

### Reorder CMS columns by dragging

Drag a column header in the CMS to move the column. The Show As column is now hidden by default.

### Scene fields in text variables

Text variables accept \[scene.field\] as well as \[panorama.field\].

### Fit and align images in media scenes

Media scenes in the image viewer can fit inside or fill the view, and you can choose how the image is aligned.

### Show, hide and delete the whole selection (improved)

With several hotspots selected, the eye and trash buttons act on all of them.

### Delete in an action popup (fixed)

Pressing Delete while an action popup is open no longer deletes hotspots, but the action instead.

### Lighter CMS popovers (improved)

CMS popovers and the date picker use the lighter, rounded look of the rest of the editor.

### Bundled tours keep their settings (fixed)

A tour bundled into an export now uses its own tour settings.

## 0.3.15

### Link preview in exported tours

The Export panel now has a Sharing section, so a tour you export as a ZIP can have its own title, description and image when someone shares the link.

- Set them under Sharing, with a preview of how the link will look.
- Enter the Tour URL, the address where you will host the tour, so the image can show. Without it the title and description are still included.
- They are saved with the project, so the next export starts from the same values.

### Images you import stay in Assets (improved)

An image you import or paste into a hotspot's Appearance is now kept in Assets. Resetting the image on that hotspot no longer takes it out of the list, so you can pick it again for another hotspot, or remove it from the Assets page when you are done with it.

### Exported tours with pasted images open again (improved)

A tour with images pasted or imported into hotspots could stay black after you uploaded it, because the export copied those images into its CMS file as well, making it tens of megabytes. The CMS file now points at the exported image files, so it stays small and the tour opens right away.

A hotspot that opens a linked tour exported along with it now works on storage hosts such as S3 too, instead of showing an error page.

Large images in the skin are exported as files too, so a tour with one starts sooner.

Published linked tours load much faster: their panorama tiles and tour data are now kept by the CDN, instead of being fetched from storage on every visit.

### Count hotspots in text (experimental)

Write [count hotspot.preset = Red] in a text and it shows how many hotspots in the panorama use the Red preset, so a label like Red (21) keeps itself up to date. Any field works, for example [count hotspot.status = Available]. [count] on its own counts every hotspot, and or and and combine conditions, as in [count hotspot.preset = Red or hotspot.preset = Yellow]. [hotspot.preset] shows a hotspot's presets. Part of Conditional text under User preferences, Experimental features.

### Copy actions to other hotspots and skin components

Right-click an action to copy it, or a trigger such as On click or tap to copy all its actions. Right-click below the actions to copy them all. Then right-click on another hotspot or skin component to paste, in either direction: pasted onto a trigger, the actions run on that trigger, so hover actions can become click actions.

### Clickable shapes inside custom HTML hotspots

In a custom HTML hotspot, a shape inside an SVG marked with data-action, such as a parking spot drawn as a polygon, now takes the click and runs the hotspot's actions, also when the SVG around it is set to let clicks through.

## 0.3.14

### Snap hotspots to the grid lines

Drag a hotspot over a surface and its edges snap onto the grid lines, so a row of paintings lines up without measuring. It's on for every surface and can be switched off per surface with Snap to lines.

- The lines it snaps to light up while you drag, with a tag saying which part rests on them: Left edge, Right edge, Top edge, Bottom edge, Center or Middle.
- The handles on those lines turn teal, so you see which side is held.
- Snapping only pulls when an edge comes close, so you can still place a hotspot freely between lines.
- Hold Option (Alt) to drop without snapping.
- Fit to cell (the former Snap to grid) now fills the whole cell.

### Move surfaces like hotspots

Drag a surface by its middle to slide it along its wall, and the hotspots hanging on it move along. Surfaces show in the hotspot list even before anything hangs on them, with the new surface icon.

### Colors for select options

Every option of a Select field can have its own color, picked with the usual color picker. The options show as colored pills in the CMS, and [hotspot.status.color] gives a hotspot the color of its current option.

### Show text only when a condition holds (experimental)

Write [if hotspot.status = Available]$[hotspot.rent]/mo[/if] and the price only shows on available floors. A line that only held a hidden condition disappears completely. Turn it on under User preferences, Experimental features, Conditional text.

### Include linked tours in the export

A tour that links to other projects can take them along. Switch on Include in this export in the Export panel, and each linked tour is exported into its own folder with working links in both directions. The export size counts them too.

### See and shrink large images

Images set in a hotspot's Appearance show their size and dimensions in the Image menu and when you hover them, and a large one gets an amber dot. They are now listed under Assets as well.

- Optimize an image at Light, Balanced or Strong, each with its result shown before you choose.
- Point at a level to see it on the hotspot first.
- The original is kept: go back to it any time, or choose Keep optimized.
- Optimize large images in Assets does them all at once.

### Paste images and numbers

Paste an image from the clipboard straight into a hotspot's Image field. Pasting values like $20,000/mo into a Number field keeps just the number.

### Smoother scene changes

Opening a tour from the start, or following a link into another project, no longer flashes a dark screen or a scene without its hotspots. The current scene stays until the next one is ready with its hotspots.

### Linked projects open on their default view

Go to another project now lands on the start scene's default view. Choose the current camera view instead if you want to keep looking the same way.

### Projects on the dashboard

Double-click a project's name to rename it. Right-click a project and choose Update thumbnail to pick one of its scenes or import an image.

### AI assistants can draw surfaces

Over MCP an assistant can list surfaces, draw new ones from their corners, change them and hang hotspots on them. It also gets the values callouts accept, so it can set up a clickable callout in a preset.

### Fixes

- Duplicating a project no longer brings along scenes that were in the trash.
- CMS sorting puts Floor 2 before Floor 10.
- Clicking a callout circle opens that hotspot, not a neighbour below it.
- An opened callout card stays next to its line when the mouse moves away.
- A skin icon's padding shows on the canvas when it was copied in from another project.
- The color picker closes when you click outside it.

## 0.3.13

### Surfaces: hang hotspots flat on walls, floors and ceilings

Draw a surface over a wall, floor or ceiling, and every embed or video hotspot you drop on it lies flat against it. No more lining up yaw, pitch and roll by hand.

- Click the square next to New group in the hotspot list to add a surface, then drag its corners onto the wall's corners.
- Or fit a hotspot with Fit corners and choose Save as surface.
- Corners snap to the corners of other surfaces, so you can build a whole room. Hold Option (Alt) to place a corner freely.
- Drag a hotspot onto a surface and it hangs there, tilting with the wall. Hold Option (Alt) while dropping to leave it loose.
- Surfaces are listed above the hotspots, with the hotspots that hang on them inside. The eye hides those hotspots.
- Surfaces only show in the editor, never in the published tour.

### A grid on every surface

Select a surface to give it a grid. Set the number of cells across and down, and turn on Snap to grid. A hotspot dropped on the surface then moves to the middle of its cell and resizes to fill it, which makes a row of paintings line up evenly.

### Copy surfaces to other scenes

Select surfaces, press Cmd/Ctrl+C, open another scene and press Cmd/Ctrl+V. The surfaces are pasted with the hotspots on them, in the same places. Handy for scenes shot from the same spot.

### Move through lists with the keyboard

The hotspot list and the skin component tree now work more keyboard friendly.

- Up and down arrows select the row above or below.
- Right arrow opens a group, surface or container, left arrow closes it, or moves up to the one that holds it.
- Cmd/Ctrl+A selects everything. With several selected, the left and right arrows close or open them all at once.
- Cmd/Ctrl-click and Shift-click select several surfaces.

## 0.3.12

### Picture frames around hotspots

Hotspots can now have a picture frame. In Appearance, add Frame with + and pick a material: Wood, Walnut, Gold, Black or White. The frame sits around the hotspot, so a video or embed hung on a wall gets a real looking frame that tilts with its corners.

- Width sets how wide the frame is.
- Mat adds a plain border between the frame and the picture, with its own color.
- The frame follows Rounding, so Circle gives an oval frame.
- Drop shadow falls from the frame.
- Works on video, text, box and embed hotspots, and can be saved in a preset.

### Pick a color from the screen

Every color picker now has an eyedropper next to the color field. Click it, then click anywhere on screen, such as the panorama or an image, to use that color. The opacity you set stays the same. Press Esc to cancel.

## 0.3.11

### Show or hide hotspots by preset

Show or hide hotspots can now pick its hotspots by preset. Under Items, choose Dynamic, add a filter, and set Field to Preset. For example, Preset includes Umbrella yellow shows or hides every yellow umbrella at once.

- Choose Includes or Doesn't include.
- Only presets applied to the hotspot itself count.
- A hotspot you give the preset later is picked up automatically.
- Skin buttons that show or hide hotspots have the same filter.

## 0.3.10

### One download link for every version

Making sure new Crafter users get the latest version immediatly upon downloading 360Crafter.

## 0.3.9

### Corner strokes

![](https://360creators.github.io/360crafter-releases/assets/v0.3.9/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.3.9/image-2.png)

Strokes have a new style next to Solid, Dashed and Dotted: Corners. It draws the stroke only at the four corners, like a camera viewfinder, around a text box, an icon or any skin component. Set Corner length to choose how far each corner reaches.

- Color, width, position, offset and rounding work as on any other stroke.
- Hover, Active and Visited can each have their own corner length, and presets can hold it.

## 0.3.8

### Delete scenes from the CMS

Right-click a row in the Scenes table and choose Delete scene. Thanks to Jeremy.

## 0.3.7

### Presets you can read at a glance

The preset chips under Style now look like the field labels. A preset that sets values of what you are editing has an orange background, and one that overrides them has a red one. The preset you are editing is solid blue, with a small Editing above its name. Click it again to go back to editing the hotspot itself.

- When the preset you are editing is also used by other hotspots, a line says "Also changes 3 hotspots". Hover it to see which ones.
- Reset hotspot values moved into the ⋮ menu.

### Turn your values into a preset

Open + Preset and choose New preset from this hotspot to turn the values you set on a hotspot into a preset. The hotspot is emptied and the new preset takes over. To add them to a preset you already have, open that chip's menu and choose Move hotspot values here.

- The + Preset menu has the same look as Add action.

### Reorder presets by priority

Drag a preset chip to change its priority. While you drag, the chips turn into numbered slots, 1 being the strongest. When you drop, every chip slides to its new place.

- Dropping a preset on the last slot now puts it last (fixed).

### Presets on skin components

Skin components work with presets the same way: the same chips and Editing label, New preset from this component, Move component values here, and numbered reordering. A preset you create by typing a name starts empty, as it does for hotspots.

## 0.3.6

### Cleaner UI

- **Hotspot size** moved from Appearance into Transform.
- Strokes, Inner shadow, Drop shadow and Backdrop filters, the things you add with +, are always the last rows of Appearance.
- Sections are reordered: Appearance, Animation, Attached, Transform, Mask, Accessibility.
- Callout, Tooltip and Radar now sit together in one Attached section. Add each with +, and once added all its settings show. Mask is greyed out while you edit a preset, since a mask belongs to one hotspot.
- Right-click a craftspace in the sidebar to hide it. It also leaves Home, with its projects. Hover the empty space under the list to show hidden craftspaces again. Useful to hide client projects that are not active anymore.
- Creating and importing a project are one New project button, on Home and in every craftspace. Empty craftspaces, scenes, overlays and skin components show an arrow to where you add the first one.
- Live font preview as you hover over different fonts

### Smaller changes

- Menus and dropdowns have a lighter, consistent look.
- Tooltips are the app's own everywhere, instead of the browser's.
- Settings and Preferences explain each option when you hover its label, and their rows and fields share one height.
- Show numbers in Preferences turns the panorama, hotspot and CMS row numbers on or off.
- Callout origin and skin alignment use a nine-way picker.
- The back arrow in the editor returns to the craftspace you opened the project from.
- The project menu is shorter: Duplicate Project, Create Backup with Media, Move to Craftspace and Delete Project.
- Move to Craftspace works again for projects with grouped hotspots (fixed), and the Move and Delete dialogs have a flat look.
- Auto Floor and Fit Corners switches show their track again (fixed).
- Dividers keep the same thickness when the app is zoomed (fixed).

## 0.3.5

### Redesigned ACTIONS!

![](https://360creators.github.io/360crafter-releases/assets/v0.3.5/image.png)

The Actions panel is now a short list per trigger. Each action is one line that says what it does, like "Go to warm\_bar\_12k" or "Wait 3 s". Click a line to edit it in a popover beside the panel, drag lines to reorder them, and add more with Add action. Most actions now read as a sentence, and Navigate to is now called Go to.

### More triggers

- Hover: While hovering undoes its actions when the pointer leaves. On pointer enter and On pointer leave are still there.
- Click: On double click or tap runs its own actions.
- Visibility: On show, On hide and While visible run when a hotspot or skin component appears or disappears.
- Scene: On enter, On leave and While in this scene now also work for interactive images, 3D models and splats.

### Wait now waits (fixed)

A Wait holds back every action after it, not only camera moves and notifications. Move camera also has a duration, and can turn the view while keeping the visitor's zoom.

### Hover on touch devices

Phones and tablets have no hover, so the center of the screen now acts as the pointer: move a hotspot under it to hover it, like gazing. Change it in Settings, Touch &amp; hover, where an optional dot marks the center.

### Shrink while panning

Hotspot minimization moved out of Actions into Design, Animation, as Shrink while panning. It now also works on hotspots without a set size.

### Smaller changes

- Show or hide skin picks components from the same tree as the Skin panel.
- Hotspot lists in actions have Select all.
- The State and Breakpoint pickers only show on the Design tab, and the CMS item tab is hidden.
- New shared link presets are called "go to".

## 0.3.4

### Craftspace pages from the editor

![](https://360creators.github.io/360crafter-releases/assets/v0.3.4/image.png)

Hover over the logo at the top of the left rail to reach the craftspace's Variables, MCP and Settings without going back to the dashboard. Each opens as a popup over the editor, with a darker look so it's clear they apply to the whole craftspace. Clicking the logo still goes back to the dashboard.

- Pick a craftspace icon with the same icon picker hotspots use

### A default craftspace

![](https://360creators.github.io/360crafter-releases/assets/v0.3.4/image-2.png)

Drag craftspaces in the sidebar to reorder them. The one on top is the default, where new projects go. Hover over it to see its Default tag.

### Snapshots on export (improved)

A snapshot of the project is now saved each time you download a ZIP, and before you restore another snapshot, so you can always go back. 

Less thinking about saving your project and having the ability to rollback if needed, it just happens when you export.

### Search engines and crawlers

Two new export options: Noindex asks search engines not to list the tour, and Block crawlers adds a robots.txt that asks all crawlers to stay away.

### Fixes

- Cmd+C copies highlighted text within the application
- Pressing ESC after clicking a button no longer leaves an orange focus ring on it
- The Publish panel closes with ESC or a click outside it, including on the header
- Tooltips inside dialogs show in front of the dialog instead of behind it
- Move to preset creates a new preset in one click when the hotspot has none yet

- File sizes below 1 GB are rounded to whole numbers

## 0.3.3

### Navigation arrows point the right way (fixed)

Arrows made with Auto-Generate Links now point toward the scene they lead to. Before, they were turned the wrong way by twice the scene's north offset.

- Set North moves a scene's navigation arrows again, and says why when none could move
- Setting north no longer clears the GPS location of the media

### See where north is

After Set North, a blue line in the scene marks north, so you can check it landed where you meant. It shows only while editing, never in preview or in exported tours. Turn it off with Guide in the North section.

### Maps (improved)

The OpenStreetMap basemap was removed, because its servers don't allow use in distributed tours. Maps that used it now open on Light.

## 0.3.2

### Cleanup behind the scenes (improved)

More groundwork for Crafter Cloud was done behind the scenes. Nothing changes in how 360Crafter works today.

## 0.3.1

### Cleanup behind the scenes (improved)

A lot of code was cleaned up behind the scenes, so 360Crafter is lighter and easier to keep improving.

## 0.2.57

### The same Appearance on every hotspot (improved)

Polygons and videos now have an Appearance section like the other hotspot types, with the same rows in the same order. Optional rows such as Inner shadow are added with + and fold away when you don't need them.

- Drop shadow on every hotspot type, and on video without chroma key
- Strokes and Backdrop filters are rows of Appearance, on hotspots and skin components
- Padding on video hotspots draws a frame around the clip with the Background or Image

### Video controls on hotspots

Play, skip, volume and a progress bar can now be shown on video hotspots, set up the same way as on a skin video. They work in preview and in the published tour, and tilt with the hotspot.

- Controls, Chroma key and Subtitles are rows of the Video section, with + to add them
- Chroma key and subtitle fields have colored labels in the skin as well

### Clearer style labels (improved)

Click a colored label to see the value each layer sets, and remove any of them with the x on its row. Removing a value from a preset you are not editing asks first. A box under the presets always says what you are editing.

- Move a hotspot's own values into a preset from that box
- Red labels are no longer struck through

### Rotation icons (improved)

The X, Y and Z rotation fields show an icon for each axis. Drag Y left and right to turn the hotspot.

### Tidier skin panel (improved)

Section headers are compact, like in the hotspot panel. An image component has one Image File field, and a video matches its clip's shape from the film icon in Aspect Ratio.

### Fixes

- Hold Shift while drawing a polygon or mask to snap to 45 degree angles
- Sliders drag smoothly and don't jump when you let go
- The selection outline hides while you edit outline fields, so the change is visible
- Labels that wrap onto two lines stay aligned
- Cmd-click resets a value in the padding and margin box, like on a label
- The Center horizontally button is gone: type Auto in the left or right margin instead

## 0.2.56

### Live preview on hover

Rest the pointer on an option and the selected hotspot or skin component shows it straight away. Move away and it goes back; click to keep it.

This way you see immediatly what something does instead of having to click it first. Makes it feel much more pro 😎

- Text alignment, case, italic, underline, font weight and text shadow
- Colour swatches and the colour area
- Stroke style, callout shape and callout origin

### Change a hotspot's type from its panel

![](https://360creators.github.io/360crafter-releases/assets/v0.2.56/image.png)

The type name at the top of the panel opens a list of the other types. Polygons convert too: a polygon becomes a box the size of its outline, and a box becomes a four-corner polygon you can reshape.

### Padding and margin box (improved)

Drag a side to change it. Hold Cmd to change the opposite side with it, or Shift for all four sides. Option-click a value to reset it.

### Centre horizontally

The button next to Spacing centres a skin component in its parent. It needs a fixed width.

### Text alignment in one place (changed)

Text is aligned with Text Formatting in the panel, so styles and breakpoints can set it. The text toolbar no longer has its own alignment buttons.

### Fixes

- Tooltips are smaller and flat, and Strokes and Callout show one tooltip instead of two
- The polygon Outline width and Corner radius sliders show their track
- Trying colours by hovering no longer adds steps to Undo

## 0.2.55

### Padding and margin box (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.55/image.png)

Padding and margin are edited in a box around the component, with a field for each side.

### Video panels (improved)

Easier to pick a video, small changes.

## 0.2.54

### Code maintenance (improved)

-

## 0.2.53

### Transitions for Active and Visited (improved)

The Transitions section on the Active and Visited tabs now takes effect. A hotspot that turns active or visited while it is on screen, for example when it gets keyboard focus, animates into that look with the state's own transitions. A state without transitions of its own uses the Hover ones, as before.

### Fixes

- Hover transitions now animate strokes too, so a hover look that only adds or changes a stroke no longer snaps into place
- Extra strokes in a Hover, Active or Visited look grow in and shrink out instead of appearing at once

## 0.2.52

### Third-party notices (fixed)

About 360Crafter, Third-party notices now lists every open source package that ships with 360Crafter, with its license and a link to its source, followed by the full license texts.

## 0.2.51

### Object detection (experimental)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.51/image.png)

Turn on Object detection under Experimental features in User preferences, which downloads about 93 MB of models once, then right-click a panorama in the editor and choose Object Detection. The desktop app looks for doors, windows, furniture, paintings, signs and other objects in the whole 360° scene, on your own computer, and shows each one on the panorama. Click a suggestion to outline the object with a polygon hotspot named after it.

- Outlines are traced closely around each object, on your computer's graphics card when it has one
- Suggestions you have already placed are left out
- AI assistants connected over MCP get the same list, so they place hotspots on objects quickly and precisely instead of searching the picture

## 0.2.50

### Assets page redesigned (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.50/image-2.png)

The Assets page works like a file manager. A Library on the left lists each kind of file with its count, the list in the middle shows the files of the kind you pick, and a panel on the right shows the file you select.

- Kinds only appear once the project has one: 360 panoramas, image scenes, 3D models, Gaussian splats, floorplans, maps, images, icons, videos, PDFs, audio and downloads
- Search any kind, or all assets at once
- Click a file's name in the panel to rename it
- Select several files with Shift-click and Cmd-click, or all of them with Cmd-A; Esc closes the panel
- Import audio files here, and import any kind from All assets
- Sizes and dimensions show for icons and images too, even when they were never stored

### See what a project and an export weigh

![Export size](https://360creators.github.io/360crafter-releases/assets/v0.2.50/image-4.png)
![Project size](https://360creators.github.io/360crafter-releases/assets/v0.2.50/image-3.png)

Click Project size at the bottom of the Library for a donut of what each kind of file takes up, and click a kind to see its files, largest first.

The Export window shows Export size the same way, before you export. It counts what actually ships: panorama tiles instead of the original images, only the media the tour uses, and the viewer itself. Hover a file such as viewer-export.js or the ZIP index to see what it is for, with Read more for the details.

### A simpler export window (improved)

The export window is down to the settings you are likely to change: Panorama URLs, Sitemap and Scroll when embedded. Connected CMS tables each get one choice, Static snapshot or Live data. Export is available on every page of a project.

### Panoramas are always tiled (changed)

Panoramas are always exported as tiles, which load faster and work on older devices. The choice between tiled and single panoramas, the minimum resolution and the loading spinner setting are gone.

### Local AI removed (changed)

The experimental local AI assistant is removed. Working with Claude and other AI assistants over MCP stays.

### Fixes

- Download works for every kind of asset, and asks where to save in the desktop app
- File sizes count the way Finder and Explorer do, so a downloaded file shows the same size in both
- Sizes under a kilobyte read as bytes, for example 654 bytes
- In the desktop app, buttons that add files say Import instead of Upload

## 0.2.49

### Airtable in the CMS

Import a table from Airtable next to Google Sheets and Baserow. Connect a personal access token once per craftspace, then pick a base, a table and a view, or paste the table's Airtable link.

- Field types come across from Airtable: text, numbers, checkboxes, dates, selects, links and emails
- Image and audio attachments are copied into the project, so they keep working after Airtable's links expire
- Linked records point at the linked table when you import it too
- The Sync button above a synced table fetches the latest data right away and keeps the fields you added in the CMS
- The line above a synced table shows its source with the source's logo, links to it, and says when it was last synced
- Click the source above a synced table to open Sync settings: pick another base, table or view, change the token, keep the table live in exported tours, or disconnect it to make it a normal table
- Columns from Airtable, Google Sheets and Baserow are read-only in the CMS, since syncing only goes one way. Add your own fields next to them for anything extra
- Exported tours ship a snapshot. To keep a table live, confirm in the export window that its token may go into the tour: give it read-only access to that base only, since anyone can read the data

### Fixes

- Linked fields can now point at rows of a table you imported from a CSV file, Google Sheet or Baserow, and show the row's name instead of its id
- Importing a table named like a built-in table, such as Hotspots, no longer replaces that table and loses the imported rows. The new table gets a number, for example Hotspots 2
- CMS table tabs no longer show a row count, and hovering a tab outlines it like the selected one

## 0.2.48

### Fixes

- Exporting a large tour no longer fails with "Array buffer allocation failed". The ZIP is now written piece by piece instead of being built in memory, so tours of several gigabytes export too. Thanks to Jeremy for reporting.

## 0.2.47

### Work with AI assistants (beta)

Let Claude or another AI assistant build your tours with you in the desktop app. Open MCP in a craftspace, turn on access, and connect Claude Desktop or any other MCP client in one click. Everything the assistant changes appears live in the editor.

- It sees the whole 360° scene, not only what is on screen, and can zoom in on any direction
- It adds, moves and restyles hotspots, edits custom HTML and builds skin components
- It uses your presets: it can create them, change them and link them to hotspots
- Choose which projects it can reach, and for each command whether it runs, asks you first or is off
- It can never delete anything, and one undo takes back a whole step it made

### Scenes and Overlays

The media list in the editor is split into Scenes, which visitors move between, and Overlays, such as floorplans and maps that only appear in the skin. The add menu is split the same way, and Show as in the properties panel moves an item from one to the other.

- The Panoramas table in the CMS is now called Scenes and has a Show As column
- New scene menus in the skin leave overlays out on their own
- Open an overlay's hotspots straight from the Assets page

### Variables in one place (improved)

A craftspace's colors, icons and numbers are on a single Variables page, and Import CSS works for icons too.

### Icon hotspots by default (improved)

A hotspot placed without picking a type is now an icon hotspot. Existing SVG hotspots keep working, but hotspots can no longer be converted to SVG.

## 0.2.46

### Gaussian splats (experimental)

Turn on Gaussian splats under Experimental in User preferences, then add a splat from the media menu. Bring a Gaussian splat PLY, as Postshot exports it, or an SPZ file. A capture of several gigabytes is compressed while it imports, and it keeps a lighter version for phones so it runs smoothly in the editor and in exported tours.

- Walk through the scene: drag to look around, WASD or the arrow keys to move, the wheel to step forward
- Set an eye height, so you see the room from where a person would stand
- Place hotspots straight onto the splat
- Captures that come in upside down are turned upright, with a switch for those that are not

### Walk mode for 3D models (improved)

Any 3D scene can switch between orbiting around the model and walking through it. Set View now saves the camera's position and direction for 3D scenes too.

### Fixes

- Changing the first setting on a scene no longer resets the other settings it came with
- Importing 3D models with the file picker in the browser works again

## 0.2.45

### Import 3DVista projects

![](https://360creators.github.io/360crafter-releases/assets/v0.2.45/image.png)

Click Import on a craftspace and choose 3DVista project. In the desktop app you pick the project's .vtp file and 360Crafter finds the media it uses next to it; in the browser you pick the project folder.

- Panoramas keep their names, order, starting view and hotspots, with 3DVista's own hotspot icons in the same places
- Floorplans come in as interactive images with their pins
- Photo albums come in as photos, named after their album
- Videos and images pinned to a wall or screen are tilted to match, as if their corners had been fitted by hand
- The skin comes along: menus, buttons, texts, scene lists, dropdowns and floorplan popups, with the tour's fonts

### See what an import brings before it starts

Before anything is uploaded, a review lists what will be imported with counts, and a Skipped list you can open shows what won't come across to set the right expectations.

### Tour soundtrack

Set a soundtrack in Project Settings and it keeps playing while visitors move between scenes. A scene can use the project's track, play its own file, or be silent, and moving between two scenes with the same track never restarts it. The soundtrack is included when you export.

### Create and import from Home (improved)

Home has New project and Import project tiles next to your recent projects. Both ask which craftspace to use when you have more than one. Right-click a project card for the same actions as its menu.

### Chroma key color from video (fixed)

Pick the key color of a video hotspot by clicking it in the video. A loupe shows the color under the pointer while you aim.

### Fixes

- A video used by several hotspots shows as one video on the Assets page, and replacing it updates all of them
- Large floorplans fit the viewer instead of opening zoomed in
- A dropdown in the skin can list a chosen set of scenes

## 0.2.44

### Variables page redesigned (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.44/variables.png)

Colors, icons and numbers now show as cards: a color as its swatch, an icon as the icon, a number as its value. Each card says whether it belongs to the project or the craftspace, and All, Project and Craftspace filter the page.

- Change a color's scope in its dialog. Moving a shared color to Project makes a copy for this project and leaves the shared one for the others.
- Renaming or deleting a shared variable asks first, because projects that use it lose it
- Numbers can be saved without a unit

### Pick a color, name it later

![](https://360creators.github.io/360crafter-releases/assets/v0.2.44/new-color.png)

The color dialog opens on the color picker, with an opacity slider. The name is optional: 360Crafter suggests one from the color you pick, like dark-green or red-50, and uses it if you leave the field empty.

### Import variables from CSS

Click Import CSS on a variables page and paste a stylesheet or choose a .css file. Every color and number custom property in it, like --brand: #11479e, becomes a variable. You see the list first and choose which ones to import.

- rgb() and hsl() colors come in as hex, keeping their opacity
- References such as var(--stone-950) come in as their value
- Names that already exist are marked, with the value they replace

### Craftspace variables in the dashboard

![](https://360creators.github.io/360crafter-releases/assets/v0.2.44/craftspace-colors.png)

The Colors, Icons and Numbers pages in the dashboard use the same cards and dialogs as a project's Variables page, and Colors and Numbers can import CSS too.

### Dashboard home

The dashboard opens on Home: your four most recent projects, then a card per craftspace with a few of its projects. The sidebar lists every craftspace, each opening to Projects, Colors, Icons, Numbers and Settings, and Search all projects finds a project in any of them.

- Craftspace settings open inside the dashboard
- Projects without an image show a 360° placeholder

### Profile picture

Add a profile picture in Preferences. It shows on your avatar in the editor and the dashboard.

### Expand a CMS row (improved)

Hover a row in the CMS and click Expand to edit every field of that record in one dialog, with arrows to move to the previous or next record.

- Hover a row number to select it, Shift-click to select a range, or select all rows from the header
- Search all tables moved to a search icon next to the view controls

### Fixes

- Deleting a project while offline no longer hangs

## 0.2.43

### Retouch the panorama in the hotspot editor

![](https://360creators.github.io/360crafter-releases/assets/v0.2.43/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.43/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.43/image-3.png)

Remove an object or blur a face or a number plate without leaving the hotspot editor. Right-click the panorama and choose Retouch Panorama, or use Retouch panorama in the panorama's properties, then paint over what should go. You see the result in place, with your hotspots on top, and Save keeps it as a new version of the panorama.

- Remove fills the painted area from its surroundings, Blur softens it (Light, Medium or Strong)
- Hold Space and drag, or pick the hand, to look around while retouching
- \[ and \] change the brush size, Cmd+Z and Shift+Cmd+Z undo and redo strokes

### Fixes

- Replacing a very large panorama (wider than 16K) no longer leaves the viewer black
- After replacing a panorama, the viewer no longer shows the old picture once its tiles are rebuilt

## 0.2.42

### Presets redesigned (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.42/image.png)

Presets felt a bit overcomplicated with the "This .. hotspot" preset followed by other custom presets. For that reason the "This .. hotspot" preset got removed and it only shows custom presets. Selecting a custom preset is simply clicking it. Clicking it again unselects it and goes back to editing only that particular hotspot or particular skin component. This way the interface looks much cleaner.

Beside that also:

- Each preset shows how many hotspots, media items or components use it
- A line under the presets says how many values are set on this item itself, with Reset all

### See what a preset change affects

![](https://360creators.github.io/360crafter-releases/assets/v0.2.42/image-2.png)

While you edit a preset, the bar names how many other items use it. Hover or click that count to list them, grouped by media with the current one first.

- Hover a hotspot in the list to see where it sits on its media's thumbnail
- Click an item in the list to go straight to it

This way you know immediatly how much impact a change on a preset has and you can immediatly go towards other items that have the same preset without having to think about it.

### Panel toggle in the bottom bar (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.42/image-3.png)

The button that hides and shows the right panel sits at the end of the panel's bottom bar. A folded panel opens again with a click anywhere on its strip.

### Larger panorama editor (improved)

The Edit panorama dialog grows with the window, so the panorama preview is bigger on large screens.

## 0.2.41

### Flatter media list (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.41/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.41/image-3.png)

Each panorama card shows its number and name in one pill on the image, and the selected one turns blue. The other cards fade back so the selection stands out.

- Scroll the selected panorama out of view and a pill with its name appears; click it to jump back
- Selected panoramas, hotspots and style scopes share one blue

### Drag a polygon onto the panorama (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.41/image-4.png)

Drag the polygon icon from the add bar onto the panorama and its first point is set where you let go. Click the rest of the points as usual.

### Search the skin tree (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.41/image-5.png)

A search field above the skin components filters the tree by name, keeping each match under its parents. The + menu keeps its own search for adding components.

### Fixes

- Every tooltip in the editor is dark, including the ones that showed up white
- The New group tooltip is shorter
- The add component menu no longer shows an Adds inside line

## 0.2.40

### One bar to add hotspots (improved)

The hotspot list has a bar with an icon for each hotspot type. Click an icon to place that hotspot, click it again to cancel, or drag it straight onto the panorama.

- Double-click an empty part of the hotspot list to open the add menu where you clicked
- Cmd/Ctrl+G groups the selected hotspots, and Shift+Cmd/Ctrl+G ungroups them
- In the media list view, a click opens the panorama and a double-click or F2 renames it

### Calmer popups and panels (improved)

Bulk Edit, License, About and Preferences now look like the rest of the editor: compact fields, small grey buttons and no white cards.

- Preferences lists its sections on the left, like Settings
- Delete project is the last section in Settings
- Bulk Edit picks a rename mode from one field, and only shows Move to and Style when they apply

### Fixes

- Grouping or ungrouping several hotspots keeps their order and saves in one step
- A context menu's submenu opens level with its row
- Renaming a panorama in the list no longer makes its row taller
- A long package name no longer pushes the third-party notices wider than the window

## 0.2.39

### Maps without a map server

![An exported tour drawing its map from its own files](https://360creators.github.io/360crafter-releases/assets/v0.2.39/offline-map.png)

Maps no longer need an API key or an outside map service. The new Light, Dark, White, Grayscale and Black basemaps draw from map data that comes with 360Crafter, and an exported tour carries the map data for its own area.

- Published tours draw their maps with no map server at all
- The editor shows street detail while online and the world map while offline
- Exporting a tour with one of these maps needs an internet connection
- The online basemaps stay available: OpenFreeMap, OpenStreetMap, Wikimedia and Esri satellite

### Choose which map labels show

![Label switches under the basemap](https://360creators.github.io/360crafter-releases/assets/v0.2.39/map-labels.png)

Map Settings has a switch for each kind of label, so a map can show only what the tour needs.

- Road numbers, street names, landmarks, transit, place names and water names
- Each switch can be part of a media preset
- Default View now sits at the top of Map Settings

### Fixes

- New maps no longer show "API key required" instead of the map
- Map thumbnails in the media list show the map again

## 0.2.38

### Calmer, more compact fields (improved)

Fields in the properties panel, the skin panel, the CMS tab and the popups share one compact, flat style without outlines.

- Anchor is a single field that opens the point grid
- Dialog close buttons are easier to see
- A new trash icon across the app

### A simpler left side menu

![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image.png)

The menu on the left is now split in two. Your pages sit at the top: Hotspots, Skin, CMS, Variables and Assets. Tools that open over the page sit at the bottom: AI, Access, Analytics and Settings, with your account below them.

- The logo takes you straight back to the dashboard
- Add Accessibility, Analytics or the AI assistant with the + above Settings, and hide one again with a right-click
- Skin, CMS and Variables are always on

### Settings open over your work

![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image-2.png)

Project settings, User preferences, Accessibility and Analytics now open as a popup, so you stay where you were.

- Settings lists its sections on the left
- Export options moved to the Export button, so you see them before the tour is built
- Snapshots and backups are one section, Backups &amp; Snapshots
- Cmd/Ctrl+Shift+S saves a backup with media

### One account menu

![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image-3.png)

The avatar menu is the same on the dashboard and in the editor: Preferences, License, About 360Crafter, Support and Sign out.

- A dot on the avatar shows background work such as tile generation

### Add with one +

![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image-7.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image-5.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.38/image-6.png)

Hotspots, interactive media and skin components are added from a + in their section header, with each option described.

- Double-click empty space in a list to open the menu at your pointer
- In the skin, hover a box and use its + to add straight inside it
- New skin components appear in the middle of the view, selected and ready to edit
- The skin's search and library now live inside its + menu

### Removing a hotspot group (improved)

The trash on a group now asks what you want: Ungroup keeps its hotspots, Delete all removes them with the group.

- Shift+Cmd/Ctrl+G ungroups the selection

### Fixes

- The media search says Search media... now that the list holds more than panoramas.
- Dragging a skin component to the very top of the tree no longer needs pixel precision.
- The Normal and Base selectors above the properties panel line up with the panel edges.

## 0.2.37

### Local AI assistant (experimental)

Design the skin and HTML hotspots in a chat with an AI model that runs on your own computer, through LM Studio or Ollama.

As a craftsman you keep ownership of your creation, also when using AI.

Turn it on in User Preferences under Experimental features, then pick your server and model.

- Opens from AI in the left side menu
- Builds boxes, text, icons, images, videos, PDFs, embeds, media views, HTML, CMS lists and the load screen
- Adds actions such as opening a panorama, showing a menu or playing a video
- Uses your panoramas, CMS tables, files and hotspots by name
- Paste or drop screenshots to show what you mean, with a model that can see images
- Saves a snapshot before every message, and any message can be rolled back from the chat

## 0.2.36

### Fixes

- The app no longer shows an error screen when using the navigation rail on the left of the editor.

## 0.2.35

### Fixes

- The Tiny Planet intro now plays for its full Hold and Fly-out time in Preview from start, instead of finishing in under a second.  
Thanks to Jeremy for reporting!

## 0.2.34

### Fixes

- Backdrop blur on hotspots shows again in the desktop app.
- Deleting a skin image, icon or video on the Assets page now removes it. The component stays in place with its media cleared, as with PDFs.
- Renaming skin assets in bulk on the Assets page no longer shows an error.
- Double-clicking where hotspots overlap picks the one under the pointer.
- A backdrop colour set behind the 360 view now shows.
- Local backups in Project Settings and the version history list load again, and restoring them works.
- Sections such as Chroma key, Mask, Accessibility and Animation remember whether they were open.
- Copying and duplicating hotspots in cloud projects works again.
- Replacing a CMS dataset with a new CSV keeps the file details.
- Deleting a project stored on your own S3 bucket also removes its files there.
- Importing a backup with a 3D model no longer points at the other computer's files. The model loads its original file and offers Optimize Model again.

### The error screen says what went wrong (improved)

When something goes wrong, the error screen now lists the error, where in the app it happened, the page you were on, and your app version and system. A screenshot of it is enough for support to see what happened.

- Copy details puts the same information on your clipboard, to paste into an email.

## 0.2.33

### Fixes

- The Assets page no longer fails while it is still loading panoramas.
- Replacing the file of an uploaded icon from its card in Assets works again.
- A dropdown in the skin that takes its options from a CMS table lists that table's fields again.

## 0.2.32

### A cleaner project grid (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.32/image.png)

Projects on the dashboard now show as a thumbnail with the name centred below it, without the card around them.

- Hover a project to show the ... button in the corner of its thumbnail. It opens the same menu as the old gear.
- The "Edited ... ago" line is gone.

### Back up a project from the dashboard

![](https://360creators.github.io/360crafter-releases/assets/v0.2.32/image-2.png)

Choose Create Backup with Media in a project's menu to download a ZIP of the project with all its media. It opens Project Settings and starts the backup there as soon as the project has loaded.

## 0.2.31

### Click a label to see where its value comes from (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.31/image.png)

Click a coloured label in the Design panel, such as Background or Font Color, to see what the setting does and the value each preset gives it, with the one in use on top. Click a preset in the list to switch to it.

- Reset sits in the same popover, next to where you clicked. Option-click on a label still resets it straight away.
- The colours match the presets at the top of the panel: blue for the preset you are editing, red for one that overrides it, orange for the others.
- The small x next to coloured labels is gone. Use the x next to your preset's value in the popover instead.

### Inherited text shows as a placeholder (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.31/image-2.png)

When a text hotspot gets its text from another preset, the text field on the preset you are editing stays empty and shows that text in grey. Start typing to give this preset its own text.

## 0.2.30

### Large panoramas import without the wait (improved)

Importing several panoramas wider than 16K now asks once for the whole batch whether to keep full resolution or cap the tiles at 16K, instead of once per file.

- Thumbnails and previews are made in the background, so the editor stays responsive while a batch imports.
- Tiles for new panoramas are generated while you are not using the editor, one panorama at a time.
- Export waits for tiles that are still being generated instead of failing.
- Very large panoramas open faster in the editor and preview, using the smaller version made when they were imported.

### Panoramas find their place in the 3D model (experimental)

Panoramas that no hotspot links together used to be lined up in a row on the floor plan. Generate 3D model now finds where each one was taken by matching the walls it sees to the walls the others see, and uses the colours on those walls to tell a room from its mirror image. Linked panoramas are still placed by their hotspots first.

### Walk-through instead of Slide To (experimental)

When the panoramas of a 3D model are already linked with Slide To, Generate 3D model offers to switch those links to the walk-through. Turn the option off and update the model to switch them back; their Slide To settings are kept.

### One walk-through duration for the whole model (experimental)

Set Walk-through duration in Generate 3D model to time every walk-through between its panoramas at once. Pick a number variable to retime them all later from one place.

### Hide the right panel

Click the small arrow on the left edge of the right panel to fold it away and give the panorama more room. Click the strip to bring it back. 360Crafter remembers your choice.

### Fixes

- New number variables in seconds are saved in seconds and show up in the list straight away. The Add button saves them without pressing Enter.
- The transition duration on older hotspots is shown in the Actions panel and used when navigating, instead of the default.
- Text typed in one hotspot's Duration field no longer shows up on the next hotspot you select.

## 0.2.29

### Experimental features

![Experimental features in User preferences, with switches for 3D models, generating a 3D model from panoramas and multiple languages](https://360creators.github.io/360crafter-releases/assets/v0.2.29/experimental-features.png)

User preferences has a new Experimental features section. Turn it on to try features that are still being built: 3D models, generating a 3D model from panoramas and multiple languages. They are off by default and apply to this device only.

### Generate a 3D dollhouse from panoramas (experimental)

![The Generate 3D model dialog with two panoramas placed on the floor plan and their floor and ceiling lines on the picture](https://360creators.github.io/360crafter-releases/assets/v0.2.29/generate-3d-model.png)

Select one or more panoramas, right-click and choose Generate 3D model. 360Crafter finds the walls, floor and ceiling and paints them from your panoramas into a dollhouse model.

- Place each panorama on the floor plan and drag walls and corners until the lines match the picture.
- Outline detail goes from a simple box to every recess the panoramas show.
- Draw tables and counters as blocks so they stand up in the model.
- Right-click the model and choose Edit 3D model to change it later. The scene keeps its name, hotspots and settings.

### Walk through the 3D model (experimental)

![Halfway through a walk-through from one panorama to the next](https://360creators.github.io/360crafter-releases/assets/v0.2.29/walk-through.png)

Navigate actions have a new transition, Walk through 3D model. Instead of fading, the camera moves through the generated model to the next panorama and arrives facing the way it went. Turn on Turn first to face the next panorama before moving.

### Hotspots placed by the 3D model (experimental)

![A generated 3D model with a hotspot where each panorama was taken](https://360creators.github.io/360crafter-releases/assets/v0.2.29/dollhouse-hotspots.png)

When you generate or update a 3D model, it can add the hotspots for you:

- On the model, a hotspot where each panorama was taken. Clicking it moves you into that panorama.
- In each panorama, hotspots to the panoramas next to it, using the walk-through.

They sit exactly where the panoramas were taken. To move them, move the panorama on the floor plan and update the model.

### Multi language translations

![The language button next to the preview button, open with English, Nederlands and Manage translations](https://360creators.github.io/360crafter-releases/assets/v0.2.29/language-button.png)

The language button next to the preview button now opens the Languages page, where you add languages and edit translations in one place. It shows as soon as the Languages module is on, also in preview, and the Languages item is gone from the left bar.

### Panorama bar starts closed (improved)

![The PANORAMA bar closed at the bottom of the properties panel](https://360creators.github.io/360crafter-releases/assets/v0.2.29/panorama-bar-closed.png)

The PANORAMA bar now starts closed when you open the editor. Click it to see the panorama settings. Selecting a hotspot slides them down again.

### Fixes

- Navigate actions on a 3D model scene now work.
- Leaving the Languages page with unsaved translations now asks before throwing them away.

## 0.2.28

### Panorama settings in a bar at the bottom (improved)

![The HOTSPOT and PANORAMA tabs are replaced by a PANORAMA bar at the bottom of the properties panel](https://360creators.github.io/360crafter-releases/assets/v0.2.28/panorama-dock.png)

Instead of PANORAMA being in tabs on top, it's now located at the bottom.

## 0.2.27

### 360Crafter is now free to use

The 14-day trial is gone. 360Crafter is now free to use with unlimited projects to craft, the app never locks and it contains 1 project to export as many times needed showing a 'Made with 360Crafter' badge on the exported tour.

Make it work for your project and then make your decision to purchase a license.

## 0.2.26

### Panorama names on the thumbnails in the CMS (improved)

The **Linked Panorama** column in the Hotspots and Group Hotspots tables now shows each panorama's name on top of its thumbnail, so you can tell panoramas apart without widening the column. Long names wrap to two lines, and hovering shows the full name.

### Hotspot Type in the Hotspots table (improved)

The Hotspots table has a **Hotspot Type** column again, at the far right. It is a select field with the options text, icon, html and video, so you can filter, group and sort hotspots by type, or pick a new type for a hotspot right in the table.

### Filter select fields by their options (improved)

When you filter a table on a select field, the value is now a dropdown of that field's options instead of a box to type in.

## 0.2.25

### Every hotspot has an accessible name (improved)

Icon and Custom HTML hotspots now carry their Accessibility title as their name, so screen readers, voice control ("click This Awesome Hotspot") and checkers like WAVE no longer report them as empty buttons. Hotspots switched to **Decorative** are hidden from assistive technology and skipped by Tab.

## 0.2.24

### Fixes

- Importing 360Crafter projects

## 0.2.23

### Video skin component continues where it stopped

A skin video component has a new **Resume on return** switch, under Loop, Muted and Autoplay. When it is on, a narrator in video skin component that is hidden while the visitor is in a panorama comes back paused, and pressing play continues from where it stopped instead of starting over. It is off by default, so existing tours keep autoplaying from the start.

### Keyboard focus finds every hotspot group (improved)

Tabbing to a hotspot group now turns the camera to it even when the group is behind the viewer, and centres the group on screen instead of leaning to one side. A group spread wider than the screen turns to its biggest cluster of hotspots, and the focus ring surrounds that cluster.

### Fixes

- The focus ring on the video narrator, other skin components and polygon hotspots now has the same thick outer and thin inner yellow line as every other focus ring.
- The focus ring on a Custom HTML component fits the content it holds, such as an embedded video, instead of leaving empty space below it.
- Tabbing through the PDF viewer's controls no longer stops on the document itself, and Tab from the last control wraps back to the first.

## 0.2.22

### Custom HTML skin components follow the tour (improved)

A Custom HTML skin component now updates as soon as the viewer navigates. Tokens such as `[panorama.name]` or a number field like `[panorama.step]` are re-read when the panorama changes, and also the moment a click asks for a new panorama, so you can build a progress timeline or a "you are here" indicator that reacts without leaving preview.

### Smooth CSS transitions in Custom HTML (improved)

When a token's value changes, Custom HTML now updates the existing elements instead of rebuilding them, so CSS `transition` and `animation` rules run. A progress bar driven by a custom property slides to its new position, and an open `<details>` card stays open.

### Fixes

- The blue selection outline of a skin component no longer shows in preview when the component was still selected in the editor.

## 0.2.21

### More control over hotspot styles

Hotspot style presets now keep explicit values, including values that happen to match defaults, so preset membership and state-specific overrides remain visible and editable. Hover, active and visited states can now carry more appearance details such as rounding, inner shadows and backdrop filters, while preserving the correct inherited values in the editor and viewer.

### Cleaner properties panels (improved)

The hotspot properties panel now uses consistent compact controls and spacing across Icon, Appearance, Callout and Tooltip sections. Boolean switches align at the start of their control column, compact numeric inputs use flat styling, and preview mode restores the selected hotspot when returning to the editor.

### CMS and editor reliability (improved)

CMS field references and editor state handling have been tightened up, with additional coverage for hotspot facing and properties-panel behaviour. Hover surfaces now keep stable hit areas while their visual state changes.

## 0.2.20

### Record audio for Play Audio actions

https://youtu.be/JjmZ5ALBm8A

![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image.png)

Press the microphone button beside **Audio file** in a **Play Audio** action to record a clip right in the editor. Pick a microphone, record, then trim it on a waveform and switch on **Enhance voice** to cut rumble and hiss, add clarity and even out the volume. Flip the switch while the clip plays to hear the difference straight away.

The recorder is a small floating panel at the bottom right that you can drag anywhere, so you can keep looking around the panorama while you speak. Press **Space** to play and pause, and click the waveform to jump to a spot.

### Edit panoramas

![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image-3.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image-4.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image-5.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.20/image-6.png)

Panorama cards on the **Assets** page now have an **Edit** button. Rotate the panorama with the offset slider, paint over objects with **Remove object** to fill them in from their surroundings, or **Blur** them out. Switch between the flat picture and a **360°** view and paint in either, zoom in for detail, and undo with Cmd/Ctrl+Z. The result is saved as a new version, so the original is always there to go back to.

## 0.2.19

### Preview on multiple devices

![](https://360creators.github.io/360crafter-releases/assets/v0.2.19/image.png)

Use the arrow beside **Preview** to open the built-in **360Crafter** preview, your default browser, an installed browser, or a **Phone or tablet…** preview. Scan the QR code on another device on the same network to preview locally without publishing to staging. Super easy to check your edits on different devices simultenously!

Start from your current panorama and camera position, skipping the loading screen, or enable **Full preview from start** to test the tour entrance. **Open in private mode** opens supported browsers in a private window; unsupported browsers are disabled while it is on.

### Keep your previews in sync

Local browser and device previews update as you edit. Enable **Sync views across devices** to navigate and look around from either 360Crafter or a connected preview, with the other views following along.

Skin panels open and close together, including images linked to the hotspot you clicked. Image zoom and pan, PDF zoom, page changes, fit mode and the part of the PDF you are looking at stay in sync across different screen sizes.

### Fixes

- Improved hotspot rendering in Safari and sharpened small text and icon hotspots in Firefox.
- Fixed taps on HTML hotspots and embedded content on iPad, and improved keyboard focus into embedded players in Firefox.
- Pressing Escape inside a skin component's controls returns focus to the component without also closing its popup.
- PDFs keep the current page visible while a zoomed view redraws, reducing flicker.
- Image fullscreen controls work with touch activation on iPad.
- Panorama settings follow the panorama currently displayed after navigating through a hotspot.

## 0.2.18

### Smaller panorama page exports (improved)

Exports now store tour data in one shared file instead of repeating it inside every panorama page. Tours with a page for each panorama take up less space and upload less duplicated data, while keeping their existing panorama URLs and accessibility outlines.

### Lower panorama memory use (improved)

The viewer keeps fewer panorama textures in memory and loads fewer linked panoramas ahead of time, with smaller limits on devices with limited memory.

### Fixes

- Pressing Enter on an HTML skin component can now move focus into an embedded iframe so its controls can be reached by keyboard. Keyboard behavior inside the frame is controlled by the embedded content.
- Text retains its configured opacity in preview and exported tours instead of automatically appearing dimmer when it has no actions.

## 0.2.17

### Follow export progress (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.17/image.png)

The export button now shows progress while the tour is prepared, uploaded and packaged. It prevents duplicate exports while one is running.

### Hotspots on iPhone and iPad (improved)

Fixed hotspots retain their position and orientation on iPhone and iPad, including their X, Y and Z rotations. Small icons render more sharply, and hotspot backgrounds, callout lines and animation colours display more consistently.

### Smoother image and PDF zoom (improved)

Pinch, use a trackpad or scroll the mouse wheel to zoom smoothly into images and PDFs. Drag with the mouse to explore an enlarged document. Zoomed PDFs redraw the visible area at high resolution so text and fine lines stay sharp after zooming.

PDF components now include **Max zoom** and **Zoom step** settings for controlling the zoom limit and the increments used by the zoom buttons.

### Choose where a box responds to clicks

In a Box's Actions tab, choose **Entire box** to make its text and icons part of the same button, or **Background only** to leave child components independently interactive. Selecting **Dialog** automatically switches the box to **Background only**.

The hand cursor stays consistent across decorative children in an **Entire box** button.

### Control zoom in a Media viewer (such as for floorplans)

Use **Enable zooming** to choose whether visitors can zoom inside a Media viewer component. Zooming starts enabled and can be disabled independently of the other interaction settings.

### Fixes

- Camera drags across hotspot surfaces no longer activate their click actions; click-triggered callouts wait until release.
- Hidden hotspots and empty areas around rotated hotspots no longer steal floor clicks.
- Hidden presenter videos let camera drags and clicks pass through, while their restore button remains usable.
- Visible presenters allow camera dragging without taking over video controls or dialogs.
- Responsive embedded videos fill their available hotspot space on iPad.
- Reduced panorama tile artefacts, stray off-screen hotspots and sticky touch hover effects on mobile devices.

## 0.2.16

### Screen-reader outline of your tour

![](https://360creators.github.io/360crafter-releases/assets/v0.2.16/image.png)

Turn on **Screen-reader outline** in Accessibility settings and your tour gains a hidden heading structure: the tour name as the page's `h1`, every scene as a linked `h2`, and the groups and hotspots of the scene being viewed beneath it. Scenes and hotspots are named by their **Accessibility Title**, so the names you already write are what a screen reader reads out.

- Scene headings are links, so a screen-reader visitor can jump between scenes without tabbing through the one they are in
- The outline is also written into the exported page, so checkers and crawlers that do not run the tour still find it
- The viewer is wrapped in a `main` landmark
- Nothing is visible on screen, and hotspots marked **Decorative** are left out

### Mark a Box as a page region

![](https://360creators.github.io/360crafter-releases/assets/v0.2.16/image-2.png)

Give a Box a **Page region** in its Accessibility section — `nav`, `header`, `footer`, `aside`, `section` or `main` — and it renders as that element instead of a plain container, so screen-reader users can jump straight to your navigation or footer. The editor warns when a choice will not work: a second `main`, two unnamed regions of the same kind, a `header` or `footer` nested inside another region, or a region that is also a button.

### sitemap.xml for your tour

![](https://360creators.github.io/360crafter-releases/assets/v0.2.16/image-3.png)

Switch on **Generate sitemap.xml** in Export &amp; Publish, enter the address where the tour will be hosted, and your export gains a `sitemap.xml` listing every panorama page plus a `robots.txt` pointing at it. Needs **Create individual panorama URLs**, since without it the whole tour is a single address.

### Heading levels in skin text (improved)

Headings in skin text now sit below your tour's own structure: a skin **Heading 1** becomes an `h3` rather than competing with the tour title. Text does not change size. A heading whose text resolves to nothing — a token with no value behind it — is no longer written out as an empty heading.

### Keyboard focus ring on polygon hotspots

A polygon hotspot a keyboard visitor has reached now draws a ring in your accessibility focus colour, sitting just outside the polygon's own outline instead of covering it.

### Hide a video

![](https://360creators.github.io/360crafter-releases/assets/v0.2.16/image-5.png)

Add a **Hide video** button to a video component's controls, so visitors can put a clip out of the way and bring it back. Turn on **Remember choice** to keep that decision on their next visit.

### Fixes

- Exported tours lost the escapes in Tailwind class names such as `left-1/2`, which made the browser drop those rules and left pins and centred elements out of position
- Focus outlines in exported tours appeared on mouse clicks as well as keyboard focus; they now follow `:focus-visible` only

## 0.2.15

### Fluid font sizes with clamp() and calc() (improved)

For design experts. Make text and boxes scale with the screen instead of jumping between breakpoints. The text component's **Font Size** now takes `clamp()`, `min()`, `max()` and `calc()` as well as a plain number, and **Size**, **Min Size** and **Max Size** accept the same expressions.

- Type `clamp(1rem, 0.9rem + 0.5vw, 1.25rem)` for text that grows with the screen between two limits
- Use `rem`, `em`, `vw`, `vh` and `vmin` in any of these fields, for example `12rem` or `min(200px, 18vh)`
- Combine them in the Size field: `calc(100% - 2rem) auto` sets the width and leaves the height alone
- Numbers and percentages work as before; an invalid expression is not saved

## 0.2.14

### New skin component: PDF

![](https://360creators.github.io/360crafter-releases/assets/v0.2.14/image.png)

Let visitors read documents without leaving the tour. Add a **PDF** component, then use PDF file to upload a document, choose one from Assets, or enter an external URL.

- Choose single-page navigation or continuous scrolling, an initial page, and fit-page or fit-width
- Enable only the controls you need: all PDF controls start off, and each has its own override indicator
- Drag the control handles to arrange the buttons, choose their placement, and optionally enable download
- Use **+ / −** to zoom and **WASD / arrow keys** to pan while zoomed in; hold **Shift** to move faster
- Uploaded PDFs and the reader are included in exports; large documents load in parts when the host supports it

### Zoom into skin images

![](https://360creators.github.io/360crafter-releases/assets/v0.2.14/zoomimg.gif)

Turn on zoom controls for a skin image so visitors can explore a map, plan, or detailed photograph. Choose the buttons, their order and position, the maximum zoom, and whether wheel zoom and dragging are available.

Keyboard visitors can zoom with **+ / −**, reset with **0**, and pan with **WASD / arrow keys**, using **Shift** for larger movements.

### Draw attention to hotspots

https://youtu.be/xr43GESyads

Give a hotspot a **Pulse** ring or **Glow** halo, with your own colour, timing, size, and fade-out. Keep the effect running, or stop it after the hotspot is hovered, clicked, or visited.

### More control over keyboard navigation (improved)

When going into your Accessibility settings, choose whether keyboard navigation stops on the panorama before entering its hotspots, adjust the camera movement speed, and override the hotspot order for individual panoramas. Custom HTML links, buttons, and action zones can also be reached from the keyboard.

### Video controls and dialogs

![](https://360creators.github.io/360crafter-releases/assets/v0.2.14/image-2.png)

Add play/pause buttons, mute button and volume sliders to your video skin component.

### Embed your virtual tour in iframe without scroll jail

When using the loading screen and embedding the virtual tour on your website, your website visitors won't be annoyed that they can not continue scrolling on the website as the embedded iframe might be 100% width. Now it only catches the scroll the moment you hide the loading screen to zoom in or out inside panoramas.  
Nothing to do, it's set as the default in the project settings &gt; export settings.

### Fixes

- Undo restores a deleted skin selection and its children together in one step
- Transparent parts of keyed skin videos let pointer interactions pass through
- Keyboard focus stays visible over media viewers and masked content
- Hotspot hover effects no longer fail when an icon wrapper is missing
- Cancelling a PDF page request no longer blocks later document renders; page rendering has loading and retry feedback
- Bulk hotspot renaming supports replacing the entire name with **Overwrite**

## 0.2.13

### Tab order for keyboard visitors

![](https://360creators.github.io/360crafter-releases/assets/v0.2.13/image-3.png)

Every **skin** component now has a **Position** in its Accessibility section, listed in the order a visitor meets them: before the panoramas, on the panorama, inside the panorama before its hotspots, inside it after its hotspots, and after the panoramas. A back button can come right after the panorama; a menu can come first.

- Tab walks the panoramas; **Enter** goes inside one, **Esc** comes back out
- Enter on a skin video or a floorplan steps into its buttons or pins
- A popup box can be a **Dialog**: it takes focus when it opens, keeps Tab inside, hides the page behind it from screen readers and closes on Esc
- After the loading screen, focus starts on the first control placed before the panoramas
- New project setting **Hotspot order**: follow the hotspot tree, or start with what is in front of the visitor and end with what is behind

### Maps and interactive images stay out of the main viewer

![](https://360creators.github.io/360crafter-releases/assets/v0.2.13/image-2.png)

A map or interactive image has a new **Main viewer** switch. New ones start switched off, so Preview, published tours and keyboard cycling skip them and show them only in a skin's own media viewers. Existing media is unchanged. Floorplan and maps are usually only used in an additional media viewer.

### Rename hotspots in bulk (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.2.13/image.png)

Bulk rename has a new **Overwrite** tab that gives every selected hotspot the same new name.

### Fixes

- Exported tours show the keyboard focus ring in your chosen colour on skin controls, video buttons, floorplan pins, panoramas, hotspot groups and HTML hotspots, including masked ones
- Exported tours load video subtitles, and the focus label has its dark background again
- Pressing Tab after the last hotspot no longer lands on invisible stops, and text and box components are only a Tab stop when their Tab Order says so
- Showing a skin component from a panorama's enter or leave action no longer pulls keyboard focus off the panorama
- Link hotspots show the name of the panorama they go to

## 0.2.12

### Video subtitles & controls

Add an .srt or .vtt file to a video hotspot or a skin video and the captions play with
the clip. Choose whether they show on the video or across the skin, then set the font,
size, colours, outline, position and width. Visitors get a **CC** button in the skin video
controls to switch them on or off.

Skip back and Skip forward are now separate switches. The progress bar can sit above or
below the buttons, and the buttons can be placed left, centre or right. A video using
**contain** can be aligned within its frame.

Watch the walkthrough: https://www.youtube.com/watch?v=ef6sa26joZo

### Feather

https://youtu.be/UmX0BIFzoMw

Inside the Mask section there's a new property: Feather
To make hotspots blend in better with panoramas. This new property is for all hotspot types: text, icon, video, polygon, html.

### Trim and crop videos in Assets

Trim the start and end of an uploaded video, or drag the frame to crop it, without
leaving the Assets page. Save the result as a new version or replace the original. Edits
are processed in your browser. Subtitle files now have their own section in Assets, where
you can edit or replace them.

https://youtu.be/wVjCOUanxdI

### Merge duplicate icons

Select two or more icons in Assets and choose **Merge** to keep one. The others take on
its artwork and name everywhere they are used.

### Custom HTML hotspots have Strokes and States

Custom HTML hotspots now have **Strokes**, including Inside, Center and Outside
positions and extra strokes.

And **States** (Normal, Hover, Active, Visited).

### Shadow inside hotspots

Text, icon and Custom HTML hotspots take an inner shadow. Videos, polygons and other
hotspots get a **Feather** control, and video planes get rounded corners.

https://youtu.be/DfQqW34IfPc

### Hotspot names and text tokens (improved)

It's quite annoying to rename **Hotspot 2** to the text that you placed inside that text hotspot. So from now on it will read the first textline using **[hotspot.text.1]** as a variable in the hotspotname. You can also use [panorama.name] or [target.name] (target panorama that you're navigating to) to keep your hotspot names organized.

### Fixes

- Editing a style preset is now one undo step, and undo restores the preset itself.
- Skin videos no longer restart while you edit, and stop when you leave preview.
- Custom HTML hotspots no longer gain a background on hover, active or visited.
- Clicks on a video that uses an aligned **contain** fit land on the right spot.

## 0.2.11

### Skin video controls

![](https://360creators.github.io/360crafter-releases/assets/v0.2.11/image.png)

The skin video component has optional playback controls: play/pause, a play overlay,
skip back and forward, a progress bar, and a darkened backdrop behind them. All are off
until you turn them on.

### Assets: upload images and videos

![](https://360creators.github.io/360crafter-releases/assets/v0.2.11/image-3.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.11/image-2.png)

The Assets page accepts image and video uploads, and **Copy local path** gives you the
path to paste into a URL field or HTML. Exports bundle those files automatically.

### Embeds in Custom HTML

Custom HTML hotspots and the HTML skin component can now embed trusted iframes, such as
Vimeo and YouTube players. Video components in the skin also play Vimeo and YouTube links.
A hotspot with a click action runs it even when an embed sits underneath.

### Custom HTML editor brackets (improved)

The code editor highlights the matching bracket next to the caret, and the caret no
longer drifts from the text on long lines.

### Fixes

- Panorama actions are shown and saved on the selected preset chip, and Custom HTML presets keep their actions.
- Text components follow the Component Tree order instead of always sitting in front.
- Scrolling over HTML that scrolls itself no longer zooms the panorama.

## 0.2.10

### Choose a minimum panorama resolution

In **Project Settings → Export & Publish**, choose the **Minimum panorama resolution**
for tiled panoramas: Automatic, 2K, 4K, 8K or 16K. The editor and exported tours reuse
existing tiles and start at the selected level or higher, within source and device
limits. Higher minimums may take longer to load; single-image panoramas are unaffected.

### Slide-To transitions (improved)

Slide-To prepares the destination panorama before movement begins and postpones
background detail updates until arrival finishes, reducing pauses during the switch.

### Fixes

- Destination hotspots appear with the panorama as you slide into it.

## 0.2.9

### Search across all CMS tables

![](https://360creators.github.io/360crafter-releases/assets/v0.2.9/image.png)

The CMS page has a new **Search all tables** box. Type to see matching rows from every
table with the field they matched in, and pick one to jump straight to that row. Press
Enter to filter the table you are looking at by the same text.

### Corner-fit a hotspot onto a surface (improved)

Drag the four corner handles onto the corners of a flat surface in the panorama, then
press **Apply**. Corners now move exactly where you drag them, nothing shifts until you
apply, and **Reset** puts them back.

### Style indicators in more places (improved)

Accessibility title and description, and all the Tooltip fields, can now live in a
preset and show the blue, orange and red indicators. Option-click or Cmd-click a coloured
label to clear it back to the inherited value. Collapsed Accessibility, Transform,
Callout, Tooltip and Mask sections show a coloured dot when something inside is set.

### Fixes

- Cmd+Z and Cmd+Shift+Z in the desktop app now undo and redo hotspot moves and Skin edits
- The Load screen in the Skin can use the same layout options as a box and always stays on top
- Dragging a hotspot group moves all its children as one undo step
- Preset and Skin style dropdowns close with Esc, focus their search field on open and no longer show a needless scrollbar
- The Skin component list dims everything outside the container you are working in

## 0.2.8

### Polygon hover, active and visited states

![](https://360creators.github.io/360crafter-releases/assets/v0.2.8/image.png)

Polygon hotspots now have the same state dropdown as icon and text hotspots. Pick
**Hover**, **Active** or **Visited** and set a fill and outline colour and opacity
for that state; anything you leave unset keeps the normal look. Active and Visited
follow the same rules as other hotspots: a polygon is active when it links to the
panorama you are in, and visited when it links to one you have already seen.

### Fixes

- Polygon and video mask outlines no longer show over the canvas while you edit the Skin

## 0.2.7

### Fixes

- The **+** menu for adding an action no longer runs off the bottom of the window on
  shorter screens — it now stays fully visible and scrolls when the list is taller
  than the space available

## 0.2.6

### HTML component in the Skin

![](https://360creators.github.io/360crafter-releases/assets/v0.2.6/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.2.6/image-2.png)

Paste your own HTML and CSS straight into a skin component, the same way the HTML
hotspot already works. Bind content with `[hotspot.name]`, `[panorama.field]` and
`[var.name]` tokens, style it with your project's colour and size variables, and
make any element clickable by marking it `data-action="name"` and picking that
name under **Trigger element** in Actions. Drop one inside a CMS List and every
row renders the same snippet with its own record.

### A better HTML editor

![](https://360creators.github.io/360crafter-releases/assets/v0.2.6/image-3.png)

The code box you write those snippets in — for hotspots as well as components —
grew the things you reach for while editing:

- Collapse and expand blocks like `<style>`, `<section>` or any `<div>`, with
  **Collapse all** to fold the whole snippet at once
- Open it fullscreen in a popup, with your selection carried across both ways
- `⌘F` opens the search with the cursor already in it; Escape clears the search,
  Escape again closes the popup
- Click a detected variable to jump to it in the code, and click again to step
  through its other uses
- See which elements you are editing, similar to working in the browser console.

### Fixes

- Menus and dropdowns no longer run off the edge of the window or get cut off by
  the panel they sit in — the right-click menu on the canvas, the preset menus,
  and the `[` variable list all stay fully visible now

## 0.2.5

### Fixes

- Drawing a polygon hotspot no longer refuses a point just because the outline,
  if closed right there, would cross itself — you can place points freely and
  fix a fold with later points (a crossing outline is still caught when you
  finish the shape)

## 0.2.4

### Fixes

- Videos, images and audio you upload to a hotspot or skin component now play in
  an exported tour instead of pointing at a file that only exists on your computer
  (links to media hosted elsewhere are left as they are)

## 0.2.3

### Fixes

- A hotspot's mask is no longer lost the next time anything about the hotspot
  changes
- Hotspots no longer change sizes based on screensize.

## 0.2.2

### Security updates (improved)

This release brings 360Crafter's underlying components up to their current
versions. Nothing in the app looks or behaves differently — it is the same
editor on newer foundations.

## 0.2.1

### Everything the editor gained since 0.1.24

The app and the editor it runs were built from two separate repositories, and
they carried two separate version numbers — the editor had reached 0.1.46 while
the app it shipped inside was still counting from 0.1.24. They are one project
now, on one version, so this release collects every editor change made since
0.1.24 and hands it to you in a single update.

- Hotspots hold their place on the wall through a **Slide To**
- Masks have a Cut/Keep direction, and cut-outs draw on video and polygon
  hotspots
- Callout, Tooltip and Radar settings inherited from a preset now show on the
  hotspot itself
- Per-panorama styling for linked hotspots, skin video, and hotspot corner
  fitting
- Missing panorama tiles are generated on export, and new projects default to
  tiled
- Change a hotspot's type straight from the right-click menu
- Interactive image floorplans, embeddable viewers, split compare with a
  draggable divider, and map media with the GPS overview folded in
- Media palette buttons, map fixes, and streamed backups

### Fixes

- Nothing in the app changed shape — if an update has been waiting for you,
  this is the one that brings all of it across at once

## 0.1.24

### Hotspots stay on the wall through a Slide To (fixed)

A **Slide To** used to push the camera forward towards the hotspot that was
clicked. In a cubemap panorama the picture is drawn from the view rotation
alone, so moving the camera moved the hotspots and nothing else: every one of
them slid off the thing it was placed on for the whole departure. The camera
now holds its place and the push forward is the zoom and the turn towards the
hotspot, which is what the arrival into the next panorama already did.

- The transition looks the same, minus the drift — hotspots stay on their walls
  from the first frame to the last
- **Slide To** no longer uses the crossfade sphere, which had the same drift
  and none of the anchored motion
- The still frame held over the departing panorama now includes its hotspots,
  so a video or HTML hotspot from the panorama you are arriving in no longer
  flashes over the room you are still standing in

### Fixes

- A Slide To no longer stutters at the moment it starts. The outgoing frame is
  copied straight between canvases instead of being JPEG-encoded on that frame,
  and the sharper cubemap tiles, the arriving hotspots and the neighbour
  prefetch all wait for the dissolve to end rather than landing in the middle
  of it.
- A long frame mid-transition now slows the motion instead of making it lurch.

## 0.1.23

### Each mask shape cuts or keeps (improved)

A mask used to be a list of shapes that were all taken away, with one invert
flag for the whole hotspot. Every shape now carries its own direction: **Cut**
takes its area away, **Keep** fills it back in, and the shapes apply down the
list — so a Keep traced inside a Cut brings the hotspot back through that gap.

- Switch a shape between Cut and Keep in the mask list; the order in the list is
  the order they are applied, so a Keep has to sit below the Cut it reopens
- Lets one hotspot show through a doorway inside an area that is otherwise
  masked out, which previously needed the shapes traced the other way round
- Masks saved before this open unchanged, and the short-lived whole-mask invert
  flag is cleared the next time the hotspot is saved

### Fixes

- Opening a project that uses a custom HTML hotspot preset no longer sends the
  whole properties panel into the error screen. The preset's style scope was
  looked up as if it were one of the builtin ones, which threw on every mount.
- The error screen is no longer a dead end: alongside **Refresh Page** it now
  offers **Back to Dashboard** and **Contact Support**.

## 0.1.22

### Cut people and objects out of a hotspot with Masks

A panorama is a flat photograph, so a video or a box laid onto a wall paints
over anything standing in front of it — a person, a pillar, a kiosk. The new
**Mask** section in the style panel answers that: trace what should cover the
hotspot and that shape is punched out of it, so the panorama behind shows
through and the objects in the photo read as being in front again.

- Press **+** and click around the object; click the first point again or press
  Enter to close the shape, Esc to stop drawing, Backspace to take a point back
- Click a shape to reshape it: drag a point, drag a midpoint to add one,
  Alt-click to remove one, Backspace to delete the whole shape
- Each corner rounds on its own — drag the handle beside a point, or use the
  slider — so a shoulder can be soft while the floor line stays sharp
- Works on video hotspots, HTML hotspots and polygons; several shapes can be
  traced on one hotspot and each gets its own colour in the list
- The shape is stored on the surface itself, so it keeps its place when the
  hotspot is moved, resized, tilted or fitted to new corners, and travels to
  every linked placement with the rest of the style
- **Done** leaves masking, **Clear mask** removes every shape

### Style a linked hotspot per panorama

A hotspot linked across several panoramas shares one style, so changing its
colour changed it everywhere. It now has two style chips: **All linked · N**,
which edits every placement the way it always did, and **This panorama**, which
stores overrides on the placement you have selected.

- Overrides are drawn over the shared style in the editor, the viewer and the
  export, so one panorama can carry its own colour, size or position
- The chip's × resets that panorama back to the shared style
- Resize handles follow whichever chip is selected
- Bulk edits, saves and newly created placements all keep each panorama's own
  overrides instead of copying one placement's style over the rest

### Group and sort the panorama list

The panorama list in the scene hierarchy gets a **Sort by** menu next to the
existing Group by, so a long tour can be put in the order you want to read it
in rather than the order it was imported.

- Sort by the panorama's name or by any CMS field
- Click the active field again to flip between ascending and descending
- The choice is remembered, so the list opens the way you left it
- Dragging to reorder is paused while a sort or grouping is on, since a drop
  position says nothing about the stored order

### Repeat a hotspot's background image (improved)

A hotspot's background image always tiled sideways, which printed the same
picture several times across a plain uploaded image. There is now a **Repeat**
setting — No repeat, Horizontal, Vertical or Both — with a default that suits
the source.

- A linked panorama's thumbnail still tiles horizontally, which is what lets the
  degrees-based Offset scroll the image past the hotspot's edges
- A plain uploaded image defaults to no repeat, so it is drawn once
- Hover, active and visited states each take their own Repeat

### The editor says why an action did not happen

Some actions are refused rather than failed, and until now nothing said so. A
small hint now appears right where you clicked, explaining the block and, where
there is one, offering the shortcut that clears it.

- Deleting a hotspot that follows a panorama filter used to look like it worked,
  then the hotspot came back the next time the link was reconciled. The delete
  is now refused with a hint, and the hint's button opens **Link to Panoramas**
  at the filter you have to remove first
- Works for one hotspot or a whole selection, with the hint naming how many
- Resizing while a mask is being drawn is blocked, and the hint points at the
  **Done** button in the Mask section
- **Unlink** on a selection breaks the link without touching the placements:
  every panorama keeps the hotspot it already has, they just stop following one
  definition

### Fixes

- Callout, Tooltip and Radar now show up on a hotspot when the values come from
  its preset. They used to appear only when the hotspot carried values of its
  own, so a preset-defined callout showed an empty section with a "+".
- Deleting a hotspot's last action no longer silently shadows the actions it
  inherits from its preset — the hotspot goes back to running the preset's
  actions instead of quietly doing nothing.
- A tilt solved by Fit Corners, or written by a drag in the viewer, no longer
  resets itself the next time the hotspot's style is rebuilt by linking it,
  attaching a preset or switching the editing scope.
- Clearing a polygon's tooltip text puts the Tooltip section back on offer,
  rather than leaving an empty one behind.

## 0.1.21

### New skin component: video

![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image.png)

The skin has a new **Video** component, so a clip can sit in a corner of the
frame instead of out in the scene. It is set up exactly like a video hotspot:
paste a URL or upload a file, and the same Chroma Key controls key a greenscreen
presenter out onto the tour behind them.

- Loop, Muted and Autoplay work as they do on a hotspot, with the same defaults
- Key colour, Similarity, Smoothness and Spill are the hotspot's controls, so a
  clip keyed in a panorama looks the same in the skin
- **Pick In Viewer** takes the key colour straight off the clip on the canvas
- Fit chooses whether the clip is letterboxed, cropped or stretched to its box
- **Match clip shape** sizes the box to the clip, so a presenter is neither
  cropped at the edges nor floating in empty space; an uploaded clip shapes its
  box by itself as long as you have not resized it yet

### New action: Play video

![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image-2.png)

Actions have a new **Play Video** entry, so a clip no longer has to autoplay to
ever run. Point it at a video component and pick Play, Pause, Stop or
Play / Pause.

- Point it at a video component in the skin or at a video hotspot in a panorama
- Put it on an icon or a box for a play button, or on the video itself so
  clicking the presenter starts and pauses them
- Hotspots, map pins and 3D models can drive a video too
- A clip you paused stays paused while you move around the tour, instead of
  restarting itself the next time the panorama is drawn
- Play / Pause restarts a clip that has finished, so one button is enough
- Stop rewinds to the first frame

### Drop a hotspot into a screen, wall or doorway with Fit Corners

![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image-3.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image-4.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image-5.png)

Putting a hotspot flat against something in the panorama used to mean nudging
the rotation on three axes and resizing until it looked right. **Fit Corners**,
in the Transform section, turns the four corner handles into a perspective fit:
drag them onto the corners of a screen, a poster or a doorway and the hotspot's
position, rotation and size are all solved from where you put them.

- The X, Y and Z rotation fields fill themselves in as you drag
- The four corners are the whole shape, so a square hotspot can be fitted to a
  widescreen frame — the aspect ratio lock is ignored while the mode is on
- Works for HTML and video hotspots that are set to Fixed; switching one to
  Floating turns the mode back off, since a floating hotspot faces the camera
- A corner you drag somewhere no flat rectangle could reach simply stops
  following, rather than folding the hotspot away
- One undo takes the whole fit back

### Drag a hotspot anywhere in one go

![](https://360creators.github.io/360crafter-releases/assets/v0.1.21/image-6.png)

Moving a hotspot to the other side of the room used to mean dropping it at the
edge of the viewer, turning the view and picking it up again. Now the view turns
for you: hold the hotspot near an edge and the panorama follows, with the
hotspot staying under your cursor.

- Works at every edge — left and right turn the view, top and bottom tilt it
- The closer you are to the edge, the faster it turns; move back in and it stops
- Groups and polygons can be carried around the same way

## 0.1.20

### Fixes

- 0.1.19 is now available on Mac too — the Mac download was held back by a
  signing problem, now fixed

## 0.1.19

### Faster panorama tiles, without the freeze

Big panoramas used to lock up the whole app while their tiles were generated —
a 20k panorama could leave you staring at a spinning cursor for a very long
time. Tiles are now made in the background, so you can keep working while they
build, and they finish in seconds instead.

- Importing several panoramas at once no longer piles the work up in parallel;
  they're processed one after another
- Exporting a tour with missing tiles no longer fails: the tiles are generated
  first, Background processes opens so you can follow along, and the export
  carries on by itself
- New projects start with **Compatible tiled panoramas** switched on

## 0.1.18

### Presenting 360Crafter updates

Presenting the updates nicely in this new 360Crafter updates window.

- The window now also opens once after an update has installed, so you can read
  what changed in the version you just got — not only before you download it

## 0.1.17

### Compare two panoramas side by side

![Compare panoramas side by side](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-4.png)
![Move divider around](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-5.png)
![Insert it from the skin library "Split Compare"](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-6.png)

Put two views in one box and drag the divider between them to reveal more of
either side. Both panes move together, so turning one turns the other — handy
for before-and-after shots of the same room.

- The divider is styled like any other element in your skin
- Dragging is smooth now: the images no longer flash or reload while you drag
- Panoramas placed inside a skin can finally be dragged around with the mouse

### Interactive Media type: Maps

![](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-7.png)

The separate Maps page is gone. Everything it did is now part of a map you add
to a tour, so you set it up in the same place you use it.

- Search for a place by name and the map flies straight to it
- Set Location can open on one of your own tour maps, keeping its style and
  starting view
- The map pin shows up properly again instead of a broken image

### Auto-linking panoramas navigation hotspots

![](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-8.png)
![Inside panorama settings you can Set North.](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-9.png)

If your panoramas have GPS coordinates, one button creates the links between
them, and another removes them again. Assuming that the north is set correctly on each panorama.
If your panoramas do not have GPS, you can drag them on the map and it will assign the relevant GPS coördinates to them.

- Routes are drawn as dashed lines with arrows showing which way each one runs
- Two-way routes sit side by side so you can see both
- Click a line to remove that one direction

### Rounded corners on polygon hotspots (improved)

![Rounded edges around the polygon (new)](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-10.png)
![Before this update, without rounded edges](https://360creators.github.io/360crafter-releases/assets/v0.1.17/image-11.png)

Polygon hotspots get a Corner radius setting, so a hard-edged outline can be
softened into a rounded one. Corners stay evenly rounded whether they're sharp
or wide, and the points you drew stay where you put them.

### Fixes

- Options you typed into a CMS select field were thrown away if you clicked Save
  without pressing Enter first. They're kept now.
- Moving a shape hotspot left its outline and handles behind until you let go of
  the mouse. They follow along as you drag.
- The loading screen now accepts components dropped inside it, like other
  containers.
- Setting north on a project stored on your own computer no longer fails.
- Map thumbnails stop drifting. A map’s card in the media list used to follow the camera live while you were panning and zooming around. Now it always shows the view you deliberately saved with “Set View”.
- Backup of large projects works now as well which gave an error before "Array buffer allocation".

## 0.1.16

### Rich text editor (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/great-lounge-4.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/image-3.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/image-4.png)

Text hotspots and the text skin component now take rich text instead of a single
styled string. One text component can hold a heading and its description, so
there's no need to stack two components.

- Dynamic titles and descriptions
- Ordered and unordered lists
- Per-heading style overrides
- Turn a link into an action — for example, move the camera to a hotspot from a
  list

### Multi-select fields

![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/multi-select.png)

The editor's `Single Select` field is now a `Select` field, with an option to
allow multiple values. Can also be used inside the Rich text editor (un)ordered lists.

### Text button with icon (improved)

![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/button.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.16/button-library-3-2.png)

An `auto`-width box used to always stretch to `100%`, so text + icon buttons didn't really work.
This text+icon button has also been added to the built-in library.

### CMS List pagination

![53 panoramas divided by 8 means 6 pages with 8 items and the 7th page with 6 items.](https://360creators.github.io/360crafter-releases/assets/v0.1.16/pagination-2.png)

Loading all items at once may reduce loading speed. With pagination you split up the total amount by a number of your choice and it will show you options to see the next or previous sub-list.

### Fixes

- Column auto-flow grids collapsed their first item into a zero-width `1fr`
  track, drawing item 1 underneath item 2. Implicit columns are now sized
  correctly.
- "Navigate to current CMS item" failed on a Box template because the click
  handler received an unbound component. Row data is now carried at every
  nesting depth.
- CMS field selectors resolve through the full ancestor chain, so an image nested
  inside a box inside a CMS List still shows its bindings.
- Deleting a craftspace no longer immediately recreates a default one.

## 0.1.15

### Skin component library

![](https://360creators.github.io/360crafter-releases/assets/v0.1.15/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.15/image-2.png)

Save any component from the tree to a library and drop it into another skin or
project, instead of rebuilding it each time. Popup is now a built-in component.

### Multi-level menus

![](https://360creators.github.io/360crafter-releases/assets/v0.1.15/image-3.png)

Group a CMS List by a field and the Skin renders it as a nested menu, so a tour
with dozens of panoramas can be navigated by area or floor.

### Callout pin and origin controls (improved)

Callouts can be pinned and given an origin point, so they stay attached where you
want them as the camera moves. Panoramas also get their own CMS tab, and the CMS
grid can be edited in place.

### Fixes

- A custom view was ignored on navigation hotspots using the Fade or None
  transition; the camera now lands where you set it.

## 0.1.14

### Panorama presets

![](https://360creators.github.io/360crafter-releases/assets/v0.1.14/image.png)

Save the settings you use most as a preset and apply them to new panorama in one
step. Such as settings for Indoor panoramas and Outdoor panoramas.

### Hotspot editor controls (improved)

Reworked panorama and transform controls in the hotspot editor, plus tidier
preset controls for hotspots and skins.

### Min and max FOV panoramas

![](https://360creators.github.io/360crafter-releases/assets/v0.1.14/image-2.png)

Panoramas can carry their own minimum and maximum field of view.

## 0.1.13

### Fixes

- On Windows, dragging inside a panorama could start a native image drag instead
  of turning the camera.

## 0.1.12

### CMS grid toolbar

![](https://360creators.github.io/360crafter-releases/assets/v0.1.12/image.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.12/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.12/image-3.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.12/image-4.png)

Hide, filter, group and sort columns straight from the grid toolbar, with field
type icons and collapsible groups.

### Colour-coded filters and named views

Filters and columns can be colour-coded, and a set of filters, sorting and
visible columns can be saved as a named view to switch between.

### Breakpoints for every property (improved)

Any property can now differ per breakpoint, not just a chosen few.

### Export dialog (improved)

Before exporting, the dialog reviews which data connections need syncing, so a
tour doesn't ship with stale CMS data.

### Fixes

- `Cmd+Z` undo in the CMS grid.
- Custom CMS tables are now included in project backups.

## 0.1.11

### CMS quick-edit in the properties panel

![](https://360creators.github.io/360crafter-releases/assets/v0.1.11/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.11/image.png)

A hotspot's CMS fields can be edited from its properties panel, without switching
to the CMS.

### Callout reveal animations

Callouts can animate into view instead of appearing instantly.

### Callout rendering (improved)

Sharper callout rendering, and linked CMS fields keep their formatting when shown
in a callout.

## 0.1.9

### Linked hotspots and camera action timeline

![](https://360creators.github.io/360crafter-releases/assets/v0.1.9/image-2.png)
![](https://360creators.github.io/360crafter-releases/assets/v0.1.9/image.png)

Link hotspots together and sequence camera moves on a timeline, to guide visitors
through a tour rather than leaving every move to them.

### Fixes

- Windows installer created its shortcuts unreliably.
- Mac builds occasionally failed to notarize, which could block an update.

## 0.1.8

### Fixes

- Windows installer shortcut hook.

## 0.1.7

### Fixes

- Mac install reliability.

## 0.1.6

### New action: audio

![](https://360creators.github.io/360crafter-releases/assets/v0.1.6/image.png)

Play, pause and stop audio from any action, so a hotspot or skin button can
control narration or ambient sound.

### Download a file from your assets

![](https://360creators.github.io/360crafter-releases/assets/v0.1.6/image-2.png)

Every asset in the library has a download button, so you can pull the original
file back out of a project.

### Optional desktop shortcut on Windows

The Windows installer now asks whether to create a desktop shortcut.

## 0.1.5

### Fixes

- Outline buttons had a low-contrast hover state.

## 0.1.4

### Fixes

- Fixed a glitchy black stripe shape appearing on tablets and mobile devices
- Fixed overusage of ram

## 0.1.3

### Public Beta Launch (launch)

It's been a while working hard on 360Crafter. Today I can proudly announce that the beta version of 360Crafter is available to download. I'm extremely excited and curious to hear opinions.
