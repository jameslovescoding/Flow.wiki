# Wireframe of Flow

## Landing page

![landing-page](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Wireframe_01_landing_page.png?raw=true)

## Login

Step 1: enter your email to check if it exists.

![log-in-first-step](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Wireframe_02_login_sign_up.png?raw=true)

Step 2: If the email exists, show a welcome message and ask for the password.

![log-in-step-two](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Wireframe_03_login_welcome_back.png?raw=true)


## Sign up

Step 1: enter your email to check if it exists.

![sign-up-step-1](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Wireframe_02_login_sign_up.png?raw=true)

Step 2: If the email does not exist, set the password.

![sign-up-step-2](https://github.com/jameslovescoding/Flow/blob/main/database_schema/Wireframe_04_sign_up_choose_password.png?raw=true)

## Logout

## Upload song

Provide the user form to upload song. To make things simple, we make all songs uploaded public. We want to limit the monthly upload quote to 5 songs to protect our AWS.

![Before uploading](https://github.com/jameslovescoding/Flow/blob/main/database_schema/07_upload_music.png?raw=true)

During the uploading, the form should show the progress of the uploading, and user can continue to edit other information but submit button is disabled.

![During Uploading](https://github.com/jameslovescoding/Flow/blob/main/database_schema/08_upload_in_porgress.png?raw=true)

After the uploading, submit button is enabled and allows the user to submit the entire form with other information about this song. After the user submit all information, show the redirect information, let the user decide what to do. The user could continue to upload, or go to the song to view it.

![After uploading complete](https://github.com/jameslovescoding/Flow/blob/main/database_schema/09_after_loading_complete.png?raw=true)

## Update song

Edit a song's information using a form. The user could download or replace the current song.

![Edit a song](https://github.com/jameslovescoding/Flow/blob/main/database_schema/12_edit_single_song.png?raw=true)

## View a song

Show single song, including genre, album, thumbnail picture, likes, comments, etc.

![show single song](https://github.com/jameslovescoding/Flow/blob/main/database_schema/11_show_single_song.png?raw=true)

## Delete a song

Delete a song using the button in the drop down menu, after delete completed, redirect to user's song list.

![delete a song](https://github.com/jameslovescoding/Flow/blob/main/database_schema/13_delete_single_song.png?raw=true)

## View all songs of a user

The user can view all songs of a user by clicking on this user's profile.

![all songs of a user](https://github.com/jameslovescoding/Flow/blob/main/database_schema/10_all_uploaded_songs.png?raw=true)

## Like a song and Cancel like

The user could like or dislike a song anywhere as long as there's a like button.

![like a song](https://github.com/jameslovescoding/Flow/blob/main/database_schema/14_like_a_song_in_songs_list.png?raw=true)

## Comment on a song

The user could comment on a song in the song list or the player. The comments are shown under the comment form.

![comment a song](https://github.com/jameslovescoding/Flow/blob/main/database_schema/15_comment_a_song.png?raw=true)

## Update Comment and Delete Comment

Update and Delete a comment using the button. When the mouse hovers over the comment created by the user, the button is shown.

![edit and delete comment](https://github.com/jameslovescoding/Flow/blob/main/database_schema/16_comment_delete.png?raw=true)

## View all playlists of a user

The playlists are located at the profile under the Playlists tab.

![playlists of a user](https://github.com/jameslovescoding/Flow/blob/main/database_schema/19_view_all_playlists_of_a_user.png?raw=true)

## Create a playlist

![Create playlist](https://github.com/jameslovescoding/Flow/blob/main/database_schema/17_create_playlist.png?raw=true)

## View a single playlist

![view songs in the playlist](https://github.com/jameslovescoding/Flow/blob/main/database_schema/18_view_songs_in_playlist.png?raw=true)

## Add or Remove a song to the playlist

![Edit songs in playlist](https://github.com/jameslovescoding/Flow/blob/main/database_schema/22_edit_songs_in_playlist.png?raw=true)

Edit other information on the playlist

![Edit playlist information](https://github.com/jameslovescoding/Flow/blob/main/database_schema/21_edit_playlist_info.png?raw=true)

## Delete a playlist

Delete a playlist using the button in the drop-down menu

![Delete a playlist](https://github.com/jameslovescoding/Flow/blob/main/database_schema/23_delete_playlist.png?raw=true)