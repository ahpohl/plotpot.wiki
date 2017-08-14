The location of the journal file ``plotpot-journal.dat`` can be changed by setting the environment variable ``PLOTPOT_JOURNAL`` to a new folder.

1. Go to Control Panel -> System and Security -> System.
2. Click on Advanced System Settings -> Environment variables.
3. Click on "New.." to create a new variable for the current user or the system.
4. Set a new variable ``PLOTPOT_JOURNAL`` with a value ``%USERPROFILE%`` to locate the journal in your home folder.

![create new](https://github.com/ahpohl/plotpot/blob/master/resources/Environment_variables_create_new.png)

5. Run ``plotpot arbintest.res`` to create a new journal.

