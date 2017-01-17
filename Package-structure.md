The main package is called greenhub. Inside it you are going to find the packages that play important roles in the greenhub project.

Currently, the structure is:

    `-- greenhub         # main package
        |-- events       # whenever there is communication between front and back end, a new class is created here
        |-- fragments    # contains the behavior of the visual content
        |-- managers     # anything that has nothing to do with the visual content
        |   |-- sampling # contains code related to the sampling of data
        |   `-- storage  # contains the GreenHubDb database class that helps handling the Realm database
        |-- models       # here we have classes that serve as recipient for the collected data
        |   |-- data     # contains classes that compose the final collection of information
        |   `-- ui       # here we find auxiliary classes for the UI
        |-- network      # package that contains classes that communicate with the server
        |-- receivers    # contains classes that are used to receive android notifications
        |-- tasks        # contains light processing tasks
        |-- ui           # contains the activities of the app
        |   |-- adapters 
        |   `-- layouts
        `-- util         # commonly used code goes here