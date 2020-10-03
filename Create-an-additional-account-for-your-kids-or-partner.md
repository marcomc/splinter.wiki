* [Description](#description)
* [Install Splinter](#install-splinter)
* [Customise the profile settings for the new user](#customise-the-profile-settings-for-the-new-user)
    * [Set the new user system preferences](#set-the-new-user-system-preferences)
    * [Upload your custom profiles to your Github account](#upload-your-custom-profiles-to-your-github-account)
* [Create your custom configuration files](#create-your-custom-configuration-files)
* [Add custom profile and desktop background pictures](#add-custom-profile-and-desktop-background-pictures)

# Description

>Creating a new account using a provisioning tool might seem an overkill but Splinter could prove you wrong.

Using Splinter to create a new account have a few advantages:

* skip the hassle of going through all the Setup Assistant questions
* skip the manual customisation of Dock, Finder and Trackpad gestures
* create a reusable setup in case you want to create more accounts

## Install Splinter

Follow the [installation instructions](https://github.com/marcomc/splinter/wiki/Install-Splinter).

## Customise the profile settings for the new user

In `./splinter/profiles/` you will find two initial example profiles:

* base
* example

> Most commonly you will simply need to customise the `base` profile.

If you intend to create more than one new user with different personalisations then you can consider:
1. customising the `base` profile with all the common settings
2. create a copy of the `example` profile for each new user to solely contains the settings that differ for each user.

The `base` profile includes the __full set of configuration files with the full set of configuration attributes set the the most common desired values__.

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

### Set the new user system preferences

__All modules are disabled by default__, you will need to:

1. Toggle `configure_system: yes`

    # file: <base_profile>/modules.yml

    configure_system:               no

2. Toggle to `yes` only a few single system preferences you want to configure
> make sure to toggle to `no` any system preference you do not want to modify

    # file: <base_profile>/system_preferences.yml

    Dashboard_Enabled:           yes # Enable Dashboard configurations
    DesktopScreenSaver_Enabled:  yes # Enable Desktop and Screen Saver configurations
    Dock_Enabled:                yes # Enable Dock configurations
    Finder_Enabled:              yes # Enable Finder configurations
    HotCorners_Enabled:          yes # Enable Hot Corners configurations
    Safari_Enabled:              yes # Enable Safari configurations
    SetupAssistant_Enabled:      yes # Enable Setup Assistant configurations
    Trackpad_Enabled:            yes # Enable Trackpad configurations

3. Customise the Dock with the list of application you want to new user have readily available:


    # file: <base_profile>/system_preferences.yml

    Dock_PersistentApps: # A plain path string
      - /Applications/Skype.app
      - /Applications/Safari.app
      - /Applications/Google Chrome.app
      - /Applications/Firefox.app
      - .... and any of their favourite apps that you have already installed
