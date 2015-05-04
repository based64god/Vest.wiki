class Database:

	def __init__(self, path, max_age):

		'''
		Parameters
		----------
		path - A path(string) leading to the location where the database will exist
		max_age - int containing the maxium allowed age for database entries, entries too old will be deleted

		Function
		--------
		Initializes the Database with a facebook table

		Returns
		-------
		None
		'''
	def close(self):

		'''
		Parameters
		----------
		None

		Function
		--------
		Closes the database

		Returns
		-------
		None
		'''

	def clear_db(self):

		'''
		Parameters
		----------
		None

		Function
		--------
		Deletes all entries in the database

		Returns
		-------
		None
		'''

	def purge_db(self, max_age):

		'''
		Parameters
		----------
		max_age - A limit for the age of data allowed, number of days

		Function
		--------
		Purges data from database that is older than a given time

		Returns
		-------
		None
		'''

	def delete_row(self, _id):

		'''
		Parameters
		----------
		_id - string of id whose friends to delete from the table

		Function
		--------
		deletes row from table

		Returns
		-------
		None
		'''

	def insert_friends_to_db(self, _id, friends):

		'''
		Parameters
		----------
		_id - a string containing a facebook id
		friends - a list of strings containing the ids that are friends with _id

		Function
		--------
		Add the _id and its corresponding friends to the database with the date they were added

		Returns
		-------
		True - if the id and friends are added
		False - if the id and friends are not added
		'''

	def get_friends_from_db(self, _id):

		'''
		Parameters
		----------
		_id - a string containing a facebook id to get the friends for

		Function
		--------
		Retreive the data from the database

		Returns
		-------
		A list containing the friends associated with the id
		'''

	def id_in_db(self, _id):

		'''
		Parameters
		----------
		_id - a string containing a facebook id

		Function
		--------
		Check if we have the id's friends in the database

		Returns
		-------
		True - The id and their friends have been entered in the database
		False - The id and their friends have not been added to the database
		'''
