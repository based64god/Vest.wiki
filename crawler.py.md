class FBCrawler(object):

  
    def __init__(self, username, password): # -------------------------------------------------------------------------

        '''
        The Crawler class will move from page to page scraping data. The original purpose of this
        class will be to scroll down Facebook friend pages to load all of their content and to then
        parse the cource of the page to return the friends of a certain id.

        '''

    def login(this): # ------------------------------------------------------------------------------------------------

        '''
        Parameters
        ----------
        None

        Function
        --------
        Logs into Facebook using the username and password given when object is created

        Returns
        -------
        True - login was successful
        False - not able to log in
        '''

    def get_friends(this, fb_id): # -----------------------------------------------------------------------------------

        '''
        Parameters
        ----------
        fb_id - string
            A user's Facebook ID

        Function
        --------
        Uses the Facebook mobile site (m.facebook.com) to page through a user's friends and parse their IDs

        Returns
        -------
        List of the IDs of the given user's friends
        '''

    def parse_fb_friend_page(this, text): # ---------------------------------------------------------------------------

        '''
        Parameters
        ----------
        test - string
            HTML of a user's page

        Function
        --------
        Parses user's friends from HTML

        Returns
        -------
        List of the IDs of given user's friends
        '''

    def get_friends_list(this, id_list): # ----------------------------------------------------------------------

        '''
        Parameters
        ----------
        id_list - list of strings
            list of strings to get friends for

        Function
        --------
        Get the friends for each id in a list

        Returns
        -------
        Map linking string of an ID to a list of that ID's friends
        '''

    def is_friend(this, fb_id): # --------------------------------------------------------------------------------------------

        '''
        Parameters
        ----------
        fb_id - string containing the id we want check if the crawler is friends with

        Function
        --------
        Checks if crawler account is friends with the ID whose friends its crawling

        Returns
        -------
        True - crawler is friends with ID
        False - crawler is not friends with ID
        '''

    def add_friend(this, fb_id): # -------------------------------------------------------------------------------------------

        '''
        Parameters
        ----------
        fb_id - string containing the id we want to sent a friend request to

        Function
        --------
        Send a friend request to the ID crawler is currently crawling
        (Doing so allows access to that ID's friend list)

        Returns
        -------
        True - friend request sent
        False - friend request failed
        '''     

    def remove_friend_or_cancel_request(this, fb_id): #-------------------------------------------------------------------

        '''
        Parameters
        ----------
        An id to remove from the crawlers friends

        Function
        --------
        Remove a friend or cancle a sent request so the crawler can stay under the friend limit

        Returns
        -------
        None
        '''    

    def get_name(this, fb_id):

        '''
        Parameters
        ----------
        fb_id - string
            A user's ID

        Function
        --------
        Find the full name of the user with the given ID

        Returns
        -------
        String containing user's full name
        '''

    def quit(this): # -------------------------------------------------------------------------------------------------

        '''
        Parameters
        ----------
        None

        Function
        --------
        Quits the Firefox webdriver

        Returns
        -------
        None
        '''



