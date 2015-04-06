Init:
* creates 4 tables: facebook, google, twitter, instagram (google, twitter, ig NYI)

.close()
* ends the current database session

.dropTable(tableName)
* takes the name of the table, and deletes it

.dumpTable(tableName)
* takes the name of the table, and outputs all fields and entries to the console

.stats(tableName), .predict(tableName)
* NYI

.insert(tableName, location, list of friendWith, list of friendOf)
* takes 4 arguements, tableName, location (use null for unknown location), and lists of friendWith and friendOf (note: for facebook, these will be identical since friendships are bi-directional).