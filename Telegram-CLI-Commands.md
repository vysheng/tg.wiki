Telegram CLI basically works in some kind of interactive mode: besides arguments passed at the launch of the tg process, it is controlled by keywords that need to be entered (_or sent in cases of network control_) interactively after the process is launched. Usually, when tg is ready, the user enters these in the shell telegram is running in, but since tg supports listening on a port, they can be sent over network as well. (_useful if the application is running in daemon mode or no access to the parent shell is given because of any reason_)

This way of operation is called "interactive", because the user controls the application by commands after its launch, and commands usually give individual output.

## Available commands
This is a list of all available commands in Telegram CLI. It is also available by calling the `help`-command in a running tg-cli-session.

* __accept_secret_chat__ *\<secret chat\>* Accepts secret chat. Only useful with -E option
* __add_contact__ *\<phone\>* *\<first name\>* *\<last name\>* Tries to add user to contact list
* __broadcast__ *\<user\>+* *\<text\>* Sends text to several users at once
* __chat_add_user__ *\<chat\>* *\<user\>* *\[msgs-to-forward\]* Adds user to chat. Sends him last msgs-to-forward message from this chat. Default 100
* __chat_del_user__ *\<chat\>* *\<user\>* Deletes user from chat
* __chat_info__ *\<chat\>* Prints info about chat (id, members, admin, etc.)
* __chat_set_photo__ *\<chat\>* *\<filename\>* Sets chat photo. Photo will be cropped to square
* __chat_with_peer__ *\<peer\>* Interface option. All input will be treated as messages to this peer. Type /quit to end this mode
* __clear__ Clears all data and exits. For debug.
* __contact_list__ Prints contact list
* __contact_search__ username *\[limit\]* Searches contacts by username
* __create_group_chat__ *\<name\>* *\<user\>*+ Creates group chat with users
* __create_secret_chat__ *\<user\>* Starts creation of secret chat
* __del_contact__ *\<user\>* Deletes contact from contact list
* __delete_msg__ *\<msg-id\>* Deletes message
* __dialog_list__ List of last conversations
* __export_card__ Prints card that can be imported by another user with import_card method
* __fwd__ *\<peer\>* *\<msg-id\>* Forwards message to peer. Forward to secret chats is forbidden
* __fwd_media__ *\<peer\>* *\<msg-id\>* Forwards message media to peer. Forward to secret chats is forbidden. Result slightly differs from fwd
* __help__ Prints this help
* __history__ *\<peer\>* *\[limit\]* *\[offset\]* Prints messages with this peer (most recent message lower). Also marks messages as read
* __import_card__ *\<card\>* Gets user by card and prints it name. You can then send messages to him as usual
* __load_audio__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_document__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_document_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_file__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_file_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_photo__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_video__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __load_video_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Prints file name after download end
* __main_session__ Sends updates to this connection (or terminal). Useful only with listening socket
* __mark_read__ *\<peer\>* Marks messages with peer as read
* __msg__ *\<peer\>* *\<text\>* Sends text message to peer
* __quit__ Quits immediately
* __rename_chat__ *\<chat\>* *\<new name\>* Renames chat
* __rename_contact__ *\<user\>* *\<first name\>* *\<last name\>* Renames contact
* __restore_msg__ *\<msg-id\>* Restores message. Only available shortly (one hour?) after deletion
* __safe_quit__ Waits for all queries to end, then quits
* __search__ *\[peer\]* *\[limit\]* *\[from\]* *\[to\]* *\[offset\]* pattern Search for pattern in messages from date from to date to (unixtime) in messages with peer (if peer not present, in all messages)
generate new key for active secret chat
* __send_audio__ *\<peer\>* *\<file\>* Sends audio to peer
* __send_contact__ *\<peer\>* *\<phone\>* *\<first-name\>* *\<last-name\>* Sends contact (not necessary telegram user)
* __send_document__ *\<peer\>* *\<file\>* Sends document to peer
* __send_file__ *\<peer\>* *\<file\>* Sends document to peer
* __send_location__ *\<peer\>* *\<latitude\>* *\<longitude\>* Sends geo location
* __send_photo__ *\<peer\>* *\<file\>* *\[caption\]* Sends photo to peer
* __send_text__ *\<peer\>* *\<file\>* Sends contents of text file as plain text message
* __send_typing__ *\<peer\>* Sends typing notification
* __send_typing__ *\<peer\>* Sends typing notification abort
* __send_video__ *\<peer\>* *\<file\>* *\[caption\]* Sends video to peer
* __set__ *\<param\>* *\<value\>* Sets value of param. Currently available: log_level, debug_verbosity, alarm, msg_num
* __set_password__ *\<hint\>* Sets password
* __set_profile_name__ *\<first-name\>* *\<last-name\>* Sets profile name.
* __set_profile_photo__ *\<filename\>* Sets profile photo. Photo will be cropped to square
* __set_ttl__ *\<secret chat\>* Sets secret chat ttl. Client itself ignores ttl
* __set_username__ *\<name\>* Sets username.
* __show_license__ Prints contents of GPL license
* __stats__ For debug purpose
* __status_online__ Sets status as online
* __status_offline__ Sets status as offline
* __user_info__ *\<user\>* Prints info about user (id, last online, phone)
* __view_audio__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_document__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_document_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_file__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_file_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_photo__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_video__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __view_video_thumb__ *\<msg-id\>* Downloads file to downloads dirs. Then tries to open it with system default action
* __visualize_key__ *\<secret chat\>* Prints visualization of encryption key (first 16 bytes sha1 of it in fact)