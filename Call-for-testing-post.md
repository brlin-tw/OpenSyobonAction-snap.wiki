## Maintenance
* [x] [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-the-unofficial-open-syobon-action-snap/10451)
* [x] [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu/comments/b23bcc/call_for_testing_the_unofficial_open_syobon/)

## Call for testing: The unofficial Open Syobon Action snap
I would like to announce a call of testing for the open-syobon-action snap.  [Open Syobon Action (オープンしょぼんのアクション)](https://github.com/angelXwind/OpenSyobonAction) is an open-source cross-platform port of the unforgiving Japanese platformer using SDL by ちく(Chiku) et. al..

![Screenshot of the game running happily in a snap](https://cdn.staticaly.com/gh/Lin-Buo-Ren/OpenSyobonAction-snap/d9b133b7/snap/local/screenshots/title-screen.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/open-syobon-action)

or, in a terminal:

    # Install the snap #
    sudo snap install --channel=beta open-syobon-action
    
    # Connect the snap to optional security confinement interfaces #
    ## Allow the game to access your joysticks ##
    sudo snap connect open-syobon-action:joystick
    
    # Launch the game #
    open-syobon-action

## What to test
* Can you properly launch the game?
* Can you use the joystick after connecting the snap to the `joystick` confinement interface?
* Do you notice any problems during the gameplay?

## How to contribute
Here's the source repository of the snap:  
<https://github.com/Lin-Buo-Ren/OpenSyobonAction-snap>  
Please report any issues regarding the use of this snap to the issue tracker:  
<https://github.com/Lin-Buo-Ren/OpenSyobonAction-snap/issues>
