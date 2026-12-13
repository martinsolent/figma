---
layout: default
title: Fashion App
parent: layout
nav_order: 2
---

# Layout & Grids - Fashion App
{: .no_toc }

In this tutorial you lay out the home screen of a fashion shopping app in Figma, then try it in a phone-sized preview. You'll use frames, a two column grid, Material Design components, images and text.

The design is a simplified version of one screen from [*eCommerce Concept - 12 App Screen* by Alfonso Severo](https://dribbble.com/shots/2051093-eCommerce-Concept-12-App-Screen).

[![The finished home screen: app bar, two banners, search bar, two cards, premium card and navigation bar](images/fashion_app_2026/finished.png){: width="360" }](images/fashion_app_2026/finished.png){:target="_blank"}

Here it is running as a prototype. The app bar stays at the top while the rest of the screen scrolls.

[![Animation of the finished prototype scrolling on a phone](images/fashion_app_2026/showcase.gif){: width="360" }](images/fashion_app_2026/showcase.gif){:target="_blank"}

## Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## What you are building

The screen is 360 pixels wide. The search bar, cards and navigation bar sit 16 pixels in from each side.

| Part | Height |
|:--|--:|
| App bar | 120 |
| Discover banner | 160 |
| Ultimate Collection banner | 160 |
| Search bar | 56 |
| Winter and Summer cards | 250 |
| Premium card | 180 |
| Navigation bar | 80 |

[![The finished screen labelled with the height of each part](images/fashion_app_2026/sizes.png)](images/fashion_app_2026/sizes.png){:target="_blank"}

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%">
	<iframe src="https://solent.cloud.panopto.eu/Panopto/Pages/Embed.aspx?id=801c9f4a-f0b6-47c4-88fb-b51f00a9f08b&autoplay=false&offerviewer=true&showtitle=true&showbrand=true&captions=true&interactivity=all" style="border: 1px solid #464646; position: absolute; top: 0; left: 0; width: 100%; height: 100%; box-sizing: border-box;" allowfullscreen allow="autoplay" aria-label="Panopto Embedded Video Player" aria-description="Fashion App (Figma) Walk-thru 2026"></iframe>
</div>

## 1. Get set up

[Download the images to use in this project](downloads/home_images.zip){: .btn .btn-purple download="home_images.zip" }

Expand the zip file before you start.

[![The five images in the expanded folder](images/fashion_app_2026/images_folder.png)](images/fashion_app_2026/images_folder.png){:target="_blank"}

In Figma, make a folder for the project. The one here is called **Design Work**. You can skip inviting people.

[![Naming a new folder in Figma](images/fashion_app_2026/new_folder.png)](images/fashion_app_2026/new_folder.png){:target="_blank"}

Open the folder, choose **Create** and pick **Design file**.

[![The empty folder with the Create button](images/fashion_app_2026/new_design_file.png)](images/fashion_app_2026/new_design_file.png){:target="_blank"}

{: .note }
If you're not on an education team, you may not see the same messages.

## 2. Find your way around Figma

A Figma design file has five main areas. The rest of this page uses these names, which match [Figma's own guide](https://help.figma.com/hc/en-us/articles/15297425105303-Explore-design-files).

[![A Figma design file with the five areas labelled A to E](images/fashion_app_2026/interface.png)](images/fashion_app_2026/interface.png){:target="_blank"}

| | Area | What it's for |
|:--|:--|:--|
| A | Navigation bar | Switches between your file, assets and other views |
| B | Left sidebar | Shows what the selected tab holds, such as pages and layers, or components |
| C | Canvas | The main workspace where you build your designs |
| D | Right sidebar | Design and prototype settings for whatever is selected |
| E | Toolbar | Tools for creating frames, shapes and text |

{: .important }
Figma's navigation bar is part of Figma. Later you add a navigation bar to the app, which is a different thing.

The help button in the bottom right corner has a list of keyboard shortcuts.

[![The keyboard shortcuts panel](images/fashion_app_2026/help_shortcuts.png)](images/fashion_app_2026/help_shortcuts.png){:target="_blank"}

## 3. Page and frame

In the left sidebar, name the page **Fashion Apps**. Name your pages, frames and layers as you go, because untitled layers soon get confusing.

[![The page renamed to Fashion Apps](images/fashion_app_2026/name_page.png)](images/fashion_app_2026/name_page.png){:target="_blank"}

Click the **Frame** tool in the toolbar, or press **F**. The right sidebar lists presets for phones, tablets and desktops. Choose **Android Medium**.

[![Frame presets in the right sidebar](images/fashion_app_2026/frame_presets.png)](images/fashion_app_2026/frame_presets.png){:target="_blank"}

In the right sidebar, set the width to **360** and the height to **1000**. This is taller than a phone screen, so the content can scroll. Rename the frame **Home**.

[![The Home frame at 360 by 1000](images/fashion_app_2026/frame_size.png)](images/fashion_app_2026/frame_size.png){:target="_blank"}

## 4. Column grid

With **Home** selected, add a **Layout guide** from the right sidebar. You get a square grid first, which suits small components. For page layout, change it to **Columns**.

[![Changing the layout guide from a grid to columns](images/fashion_app_2026/add_columns.png)](images/fashion_app_2026/add_columns.png){:target="_blank"}

Set **2** columns, with a margin of **16** and a gutter of **16**.

[![The two column grid](images/fashion_app_2026/two_columns.png)](images/fashion_app_2026/two_columns.png){:target="_blank"}

In the right sidebar you can also change the guide's colour, hide it, or remove it with the minus button.

## 5. Component library

Choose **Assets** in the navigation bar, then add the **Material 3 Design Kit** in the left sidebar. The list of libraries may look different as they are updated.

[![The list of libraries in the Assets tab](images/fashion_app_2026/add_library.png)](images/fashion_app_2026/add_library.png){:target="_blank"}

You can now browse its components in the left sidebar.

[![Material 3 components listed in the left sidebar](images/fashion_app_2026/library_added.png)](images/fashion_app_2026/library_added.png){:target="_blank"}

Name the file at the top of the left sidebar. This one is **Fashion_2026**.

[![The renamed file](images/fashion_app_2026/name_file.png)](images/fashion_app_2026/name_file.png){:target="_blank"}

## 6. App bar

In **Assets**, open **App bars** and choose the first one.

[![App bars in the component list](images/fashion_app_2026/app_bars.png)](images/fashion_app_2026/app_bars.png){:target="_blank"}

In the component preview, change the configuration to **Large**. Swap the leading icon (the back arrow) for the **menu** icon.

[![Setting the app bar configuration to Large](images/fashion_app_2026/app_bar_large.png)](images/fashion_app_2026/app_bar_large.png){:target="_blank"}

Set the headline to **Fashion App** and centre it.

[![The headline set to Fashion App](images/fashion_app_2026/app_bar_title.png)](images/fashion_app_2026/app_bar_title.png){:target="_blank"}

Drag the app bar onto the frame on the canvas until it snaps to the top, then pull in the side so it matches the frame width. It uses auto layout, so it resizes without stretching.

[![The app bar at the top of the frame](images/fashion_app_2026/app_bar_placed.png)](images/fashion_app_2026/app_bar_placed.png){:target="_blank"}

Check the layers in the left sidebar. **App bar** should be indented under **Home**.

{: .warning }
A layer that sits outside the Home frame won't show in the preview. Drag it in.

[![The app bar layer inside Home](images/fashion_app_2026/app_bar_layer.png)](images/fashion_app_2026/app_bar_layer.png){:target="_blank"}

Select the app bar and change its fill in the right sidebar. The purple used here is `#A361BB`.

[![Choosing a purple fill](images/fashion_app_2026/app_bar_purple.png)](images/fashion_app_2026/app_bar_purple.png){:target="_blank"}

Change the title and icons to white so they stand out.

[![Changing the title and icons to white](images/fashion_app_2026/app_bar_white.png)](images/fashion_app_2026/app_bar_white.png){:target="_blank"}

## 7. Discover banner

Press **F** and, on the canvas, drag a frame right across the screen under the app bar. Set its height to **160** in the right sidebar.

[![A new frame under the app bar](images/fashion_app_2026/banner_frame.png)](images/fashion_app_2026/banner_frame.png){:target="_blank"}

Add an image fill in the right sidebar and upload **man_2**. Leave it on **Fill** so it covers the whole frame.

[![The first banner image](images/fashion_app_2026/banner_image.png)](images/fashion_app_2026/banner_image.png){:target="_blank"}

Rename the frame **Discover** in the left sidebar.

[![The frame renamed to Discover](images/fashion_app_2026/banner_rename.png)](images/fashion_app_2026/banner_rename.png){:target="_blank"}

Choose the **Text** tool from the toolbar and type **Discover our sales**.

[![Adding the heading](images/fashion_app_2026/heading_add.png)](images/fashion_app_2026/heading_add.png){:target="_blank"}

If the library applies one of its own text styles, detach it in the right sidebar. Set the font to **Roboto**, **SemiBold**, size **20**, and nudge the text into place.

[![The styled Discover heading](images/fashion_app_2026/heading_style.png)](images/fashion_app_2026/heading_style.png){:target="_blank"}

## 8. Ultimate Collection banner

The second banner starts as a copy of the first. In the left sidebar, drag **App bar** above **Discover** so the layer order matches the screen. Then hold **Alt** (**Option** on a Mac) and **Shift**, and drag **Discover** straight down until it snaps underneath.

[![Dragging a copy of the Discover banner](images/fashion_app_2026/banner_copy.png)](images/fashion_app_2026/banner_copy.png){:target="_blank"}

Swap the image for **woman_1** and rename the new frame **Ultimate**.

[![The second banner with its new image](images/fashion_app_2026/ultimate_image.png)](images/fashion_app_2026/ultimate_image.png){:target="_blank"}

Move the text near the bottom, stretch the box across and centre it. Change the words to **ULTIMATE COLLECTION**, in white, SemiBold, size **24**.

[![The Ultimate Collection heading](images/fashion_app_2026/ultimate_text.png)](images/fashion_app_2026/ultimate_text.png){:target="_blank"}

Select **Home** and hide the column guide in the right sidebar to check how it looks, then switch it back on.

## 9. Search bar

In **Assets**, type **search** in the left sidebar and pick the **Search bar** component.

[![Searching for the search bar component](images/fashion_app_2026/search_component.png)](images/fashion_app_2026/search_component.png){:target="_blank"}

You only need the magnifying glass, so turn off the leading menu icon and clear the placeholder text.

[![Search bar settings](images/fashion_app_2026/search_icons.png)](images/fashion_app_2026/search_icons.png){:target="_blank"}

Drag it onto the canvas below the banners, then bring in the sides until they snap to the 16 pixel margins.

[![The search bar in place](images/fashion_app_2026/search_placed.png)](images/fashion_app_2026/search_placed.png){:target="_blank"}

## 10. Winter and Summer cards

Each card is 250 high and one column wide. The Home frame has a grey fill from here on, so the white cards stand out.

Press **F** and drag a frame across one column. Set its height to **250** in the right sidebar.

[![A card frame in the left column](images/fashion_app_2026/card_frame.png)](images/fashion_app_2026/card_frame.png){:target="_blank"}

In the **Appearance** section, give it a corner radius of **6**. Add a solid white fill, then add a **Drop shadow** effect.

[![The white card with a drop shadow](images/fashion_app_2026/card_shadow.png)](images/fashion_app_2026/card_shadow.png){:target="_blank"}

Add another fill, choose **Image** and upload **woman_2**.

[![Choosing the card image](images/fashion_app_2026/card_image.png)](images/fashion_app_2026/card_image.png){:target="_blank"}

If the picture looks washed out because it arrived at 20%, set it to **100%**.

[![A washed out image at 20 percent](images/fashion_app_2026/card_opacity.png)](images/fashion_app_2026/card_opacity.png){:target="_blank"}

You need a white strip at the bottom for a label. Change **Fill** to **Fit**, click into the image, then drag it to the top and resize it to span the card.

[![Resizing the image to leave a strip for the label](images/fashion_app_2026/card_fit.png)](images/fashion_app_2026/card_fit.png){:target="_blank"}

Rename the frame **Winter** and, in the left sidebar, move it below the search bar. Press **T**, draw a text box in the white strip and type **Winter 2026**. Use **Roboto**, **Medium**, size **16**, and stretch the box to the edges of the card so the text sits in the centre.

[![The Winter 2026 label](images/fashion_app_2026/card_label.png)](images/fashion_app_2026/card_label.png){:target="_blank"}

Hold **Alt** (**Option**) and **Shift**, and drag a copy into the other column.

[![Copying the card](images/fashion_app_2026/card_copy.png)](images/fashion_app_2026/card_copy.png){:target="_blank"}

Swap the image for **man_3** and change the label to **Summer 2027**. Rename the new layer **Summer**.

[![The Summer 2027 card](images/fashion_app_2026/card_summer.png)](images/fashion_app_2026/card_summer.png){:target="_blank"}

Hide the column guide to check your work.

[![Both cards finished](images/fashion_app_2026/cards_done.png)](images/fashion_app_2026/cards_done.png){:target="_blank"}

## 11. Premium card

Draw a frame across the full width and set its height to **180**.

[![The premium card frame](images/fashion_app_2026/premium_frame.png)](images/fashion_app_2026/premium_frame.png){:target="_blank"}

Add an image fill and upload **man_1**.

[![The premium card image](images/fashion_app_2026/premium_image.png)](images/fashion_app_2026/premium_image.png){:target="_blank"}

Change **Fill** to **Fit**, then move and scale the picture to leave a band underneath for the title.

[![Scaling the image](images/fashion_app_2026/premium_fit.png)](images/fashion_app_2026/premium_fit.png){:target="_blank"}

Add a second fill in solid white. Keep the image above it in the fill list, or the picture looks faded.

[![The image fill above the white fill](images/fashion_app_2026/premium_white.png)](images/fashion_app_2026/premium_white.png){:target="_blank"}

Add the word **Premium** with the text tool, centred in the band.

[![The Premium label](images/fashion_app_2026/premium_label.png)](images/fashion_app_2026/premium_label.png){:target="_blank"}

## 12. Navigation bar

Make the Home frame a bit taller to leave room for the last component. In **Assets**, search for **nav** and pick a navigation bar. This one has three items: **Explore**, **Saved** and **Updates**.

[![Choosing a navigation bar](images/fashion_app_2026/nav_pick.png)](images/fashion_app_2026/nav_pick.png){:target="_blank"}

Drag it onto the bottom of the screen and bring both sides in to the 16 pixel margins.

[![The navigation bar in place](images/fashion_app_2026/nav_placed.png)](images/fashion_app_2026/nav_placed.png){:target="_blank"}

Trim the frame so there isn't too much space underneath, and darken the background a little (`#C4BEBE`). The finished frame is about 1104 high.

[![The darker background behind the white cards](images/fashion_app_2026/background.png)](images/fashion_app_2026/background.png){:target="_blank"}

## 13. Prototype and preview

In the right sidebar, switch to the **Prototype** tab. Select the app bar and change its scroll position from **Scroll with parent** to **Fixed**.

[![Setting the app bar to Fixed](images/fashion_app_2026/fixed_position.png)](images/fashion_app_2026/fixed_position.png){:target="_blank"}

Tidy the layer names and order in the left sidebar. It makes the file much easier to come back to.

[![The tidied layers](images/fashion_app_2026/tidy_layers.png)](images/fashion_app_2026/tidy_layers.png){:target="_blank"}

Open the preview (**Shift + Space**) and choose **Android Large** as the device.

[![The prototype in preview](images/fashion_app_2026/preview_open.png)](images/fashion_app_2026/preview_open.png){:target="_blank"}

Scroll the screen. The app bar stays put while everything else moves underneath it.

[![Scrolled preview with the app bar still at the top](images/fashion_app_2026/preview_scroll.png)](images/fashion_app_2026/preview_scroll.png){:target="_blank"}

Try it on a real phone and use it for a round of usability testing.
