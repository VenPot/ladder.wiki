CREATE TABLE PROFILES(
   profile_id SERIAL PRIMARY KEY NOT NULL,
   PHONE TEXT NOT NULL UNIQUE,
   FIRST_NAME TEXT NOT NULL,
   LAST_NAME  TEXT NOT NULL,
   EMAIL TEXT NOT NULL,
   EMAILOPTIN Boolean,
   SKILL DECIMAL NOT NULL,
   Current_Seed INTEGER
   );
   
   
   CREATE TABLE PROPOSALS(
   PROPOSAL_ID SERIAL PRIMARY KEY NOT NULL,
   Proposer integer NOT NULL references PROFILES(profile_id),
   PHONE TEXT ,
   Day DATE NOT NULL,
   Timestamp TEXT NOT NULL,
   LOCATION TEXT NOT NULL,
   STATUS Boolean ,
   Acceptedby TEXT 
   );
   
     CREATE TABLE RANKINGS(
   NAME TEXT,
   PHONE TEXT references PROFILES(PHONE),
   RANK INT,
   WON INT,
   LOST INT,
   POINTS INT
   );
   
        CREATE TABLE MATCHES(
	Match_id SERIAL PRIMARY KEY NOT NULL,	
	winner_profile_id INTEGER  references PROFILES(profile_id),
	loser_profile_id INTEGER  references PROFILES(profile_id),
   WINNING_POINTS INTEGER,
   LOSING_POINTS INTEGER,
   proposal_id INTEGER references proposals(proposal_id),
   set1_score TEXT,
   set2_score TEXT,
   set3_score TEXT,
   set4_score TEXT,
   set5_score TEXT
   );
   
   CREATE TABLE RESETPASSWORD(
   email_id text,
   token text,
   token_expires bigint
   );
   
   
   INSERT INTO PROFILE VALUES ('6122315890','Pradeep','P','pradeep_pothineni@gmail.com','1',4.0);
   
   INSERT INTO PROPOSALS(PHONE,Day,Timestamp,location,status) VALUES ('35612273374','03/29/2018','05:30 PM','Queens','0');
   INSERT INTO PROPOSALS(proposer,PHONE,Day,Timestamp,location,status) VALUES ('Donaldson',35612273374','04/11/2018','05:30 PM','parkroad','0');
   INSERT INTO RANKINGS(NAME,PHONE,RANK,WON,LOST,POINTS) 
   
   ALTER TABLE PROPOSALS ADD PARTICIPANTS TEXT;
   
   UPDATE PROPOSALS set Acceptedby=acceptedPlayer where id=proposalID;
   
   --knowing datatypes
   =# select column_name, data_type from information_schema.columns where table_name=""; 
ALTER TABLE proposals
ALTER COLUMN proposer [SET DATA] TYPE TEXT;

ALTER TABLE tablename ADD CONSTRAINT constraintname UNIQUE (columns)
   
   
 For Access issues 
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO test;

GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public to test;


sudo service postgresql stop
sudo service postgresql start
sudo service postgresql restart


date reference 
var d = new Date(Date.now());
console.log(d.toUTCString());

var d=new Date('ms")



to auto update lastmodified; // function already in place, create column and trigger for the table 

ALTER TABLE mytable 
    ADD lastmodified TIMESTAMP;
 
ALTER TABLE mytable 
    ALTER COLUMN lastmodified 
        SET DEFAULT CURRENT_TIMESTAMP;
 
UPDATE mytable
    SET lastmodified=CURRENT_TIMESTAMP;
 
// this is already created
 CREATE OR REPLACE FUNCTION update_lastmodified_column()
        RETURNS TRIGGER AS '
  BEGIN
    NEW.lastmodified = NOW();
    RETURN NEW;
  END;
' LANGUAGE 'plpgsql';
 
CREATE TRIGGER update_lastmodified_modtime BEFORE UPDATE
  ON mytable FOR EACH ROW EXECUTE PROCEDURE
  update_lastmodified_column();

  
  
Planning session for Events,Seasons and Payments
  
Events:

event_id,event_description,event_start,event_end,update time stamp


Profiles

events - should be an array with event id's player has paid for


Seasons

season,season start, season end


Payments table

Profile_id,event_id,paid date, amount