* [Description](#description)
* [Install Splinter](#install-splinter)
* [Customise the profile settings for the new user](#customise-the-profile-settings-for-the-new-user)
    * [Set system preferences](#set-system-preferences)
    * [Set desktop and profile pictures](#set-desktop-and-profile-pictures)
    * [Set account preferences](#set-account-preferences)
* [Give Terminal permissions to modify your system](#give-terminal-permissions-to-modify-your-system)
* [Run the provisioning](#run-the-provisioning)
* [Post Provisioning manual Steps](#post-provisioning-manual-steps)

# Description

>Creating a new account using a provisioning tool might seem overkill but Splinter provides some advantages

Use Splinter when creating a new account to:

* skip the hassle of going through all the Setup Assistant questions
* skip the manual customisation of Dock, Finder and Trackpad gestures
* create a reusable setup in case you want to create more accounts
* define an idempotent repeatable process

# Install Splinter

Follow the [installation instructions](https://github.com/marcomc/splinter/wiki/Install-Splinter).

# Customise the profile settings for the new user

In `./splinter/profiles/` you will find two initial example profiles:

* base
* example

> Most commonly you will simply need to customise the `base` profile.

If you intend to create more than one new user with different personalisations then you can consider:
1. customising the `base` profile with all the common settings
2. create a copy of the `example` profile for each new user to solely contains the settings that differ for each user.

The `base` profile includes the __full set of configuration files with the full set of attributes already set to the most commonly desired values__.

>Each module has its own configuration file with its own attributes and toggles that you can customise.

        base profiles structure

        profiles/
        │
        └── base
            │
            ├── current_user.yml
            ├── dotfiles.yml
            ├── extra_packages.yml
            ├── filevault_option.yml
            ├── homebrew.yml
            ├── mac_app_store.yml
            ├── macos_apps_list.yml
            ├── modules.yml
            ├── new_user.yml
            ├── post_provision.yml
            ├── sophos-endpoint.yml
            ├── ssh_config.yml
            └── system_preferences.yml

## Set system preferences

__All modules are disabled by default__, you will need to:

1. Enable the configuration of system settings:

      ```
      # file: <base_profile>/modules.yml
      configure_system: yes
      ```
2. Toggle to `yes` only the single system preferences you want to configure
   > make sure to toggle to `no` any system preference you do not want to modify

        # file: <base_profile>/system_preferences.yml

        Configure_Dashboard:           yes # Enable Dashboard configurations
        Configure_DesktopScreenSaver:  yes # Enable Desktop and Screen Saver configurations
        Configure_Dock:                yes # Enable Dock configurations
        Configure_Finder:              yes # Enable Finder configurations
        Configure_HotCorners:          yes # Enable Hot Corners configurations
        Configure_Safari:              yes # Enable Safari configurations
        Configure_SetupAssistant:      yes # Enable Setup Assistant configurations
        Configure_Trackpad:            yes # Enable Trackpad configurations

3. Customise the Dock with the list of applications you want the new user to have readily available:

        # file: <base_profile>/system_preferences.yml

        Dock_PersistentApps: # A plain path string
          - /Applications/Skype.app
          - /Applications/Safari.app
          - /Applications/Google Chrome.app
          - /Applications/Firefox.app
          - .... 

## Set desktop and profile pictures

1. Copy the profile picture you want to assign to the new user in `.jpg` or `.png` formats into:

        `(splinter project)/files/profile_pictures/`

2. Copy the desktop picture you want to assign to the new user in `.jpg` or `.png` formats into:

        `(splinter project)/files/`

2. Specify the `path/name` in the pictures files:

        # file: <base_profile>/new_user.yml

        new_user_profile_picture: "files/profile_pictures/my_kid_picture.png"
        new_user_desktop_picture: "files/desktop_pictures/custom_desktop_image.jpg"

## Set account preferences

1. Specify the `path/name` in the configuration files:

        # file: <base_profile>/new_user.yml

        new_user_generate_ssh_key: yes
        new_user_reset_password_on_login: yes
        new_user_is_admin: yes
        new_user_update_path_for_all_shell_types: yes
        new_user_random_profile_picture:          no
        # This would require a few pictures to be put in `(splinter project)/files/profile_pictures/`

# Give Terminal permissions to modify your system
> You can always revoke these permissions once the provisioning is complete

Add the `Terminal` application (located in `/Applications/Utilities/`) to the "Full Disk Access" policy

1. Open `System Preferences -> Security & Privacy -> Privacy -> Full Disk Access`

2. Authenticate to unlock the list of allowed applications

3. Add `Terminal` to the list of allowed apps, save and close.

# Run the provisioning

1. Open the `Terminal` application and access the Splinter project directory

    > cd ~/Downloads/splinter

3. run `splinter`:
        # You need to escape spaces when defining the user's full name
        ./splinter provision -u new_username -f 'My\ Loved\ Kid' -p 'clear-text-password'

> Alternatively you can add the user's details in `splinter.cfg` (make a copy of `example-splinter.cfg`).

        # when using `splinter.cfg` you don't need to use command-line parameters
        ./splinter provision

__When logging in for the first time the new user will be requested to change its password__

# Post Provisioning manual Steps
If you are using Filevault2 encryption, remember to manually enable the newly created account to unlock to disk (otherwise they won't be able to boot the computer if it is turned off).

1. Open `System Preferences -> Security & Privacy -> FileVault`

2. Authenticate to unlock the `Enable Users...` button

3. Chose which users to allow to unlock the disk
