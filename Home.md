Welcome to the BLACKMAGIC wiki.

The FBManager tool inside BLACKMAGIC requires a very simple schema to operate. Although, if you set up your own version of this project you should future proof your schema so that future larger datasets can be imported. BLACKMAGIC also comes with a server, client, and cryptoengine. Have fun with it.

1. Drop the datasets in the src folder.
2. Change the filename pointer in FBManager to reflect the filename you're importing into your database.
3. Run FBManager to import the dataset into your database table with the schema below.
4. Use Server.java to search the database table.

CREATE TABLE `facebookusers` (
  `profileid` char(20) NOT NULL,
  `phonenumber` char(20) DEFAULT NULL,
  `firstname` char(23) DEFAULT NULL,
  `lastname` char(30) DEFAULT NULL,
  `sex` char(10) DEFAULT NULL,
  `location1` char(50) DEFAULT NULL,
  `location2` char(50) DEFAULT NULL,
  `relationshipstatus` char(25) DEFAULT NULL,
  `employer` char(50) DEFAULT NULL,
  PRIMARY KEY (`profileid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;



