**Initialize a Lab Session**

Format is:

    checkpointInit#<CourseNumber>,<CourseSection>,<LabNumber>,<NumCheckpoints>#<userId>,<firstName>,<LastName>,<0,0,0,... for number of checkpoints>
    checkpointInit#271,B,02,ComputerScienceLaboratory,5#agne16,Teofilo,Agne,0,0,0,0,0#alconcel16,Micah,Alconcel,0,0,0,0,0
    checkpointInit#777,A,01,AwesomeTimeLab,5#alconcel16,Micah,Alconcel,0,0,0,0,0#agne16,Teolo,Agne,0,0,0,0,0#farr16,Matthew,Farr,0,0,0,0,0#soh16,Nick,Sohm,0,0,0,0,0#vegdahl,Andrew,Vegdahl,0,0,0,0,0#nuxoll,Steven,Nuxoll,0,0,0,0,0#kin13,Fenne,Kin,0,0,0,0,0#ewedoin20,Howe,Ewe Doin,0,0,0,0,0

**Initialize the lab layout**

Format is:

    positionInit#<sessionId>#<numLeftRows>,<numLeftCol>,<numRightRows>,<numRightCol>
    positionInit#271B02#4,4,4,3

**Syncing checkpoints**

Format is:

    checkpointSync#<SessionId>#<checkpointList>
    checkpointSync#271B02#agne16,Teofilo,Agne,1,0,0,0,0#alconcel16,Micah,Alconcel,1,1,1,0,0
    checkpointSync#777A01#alconcel16,Micah,Alconcel,1,0,0,0,0#agne16,Teolo,Agne,1,0,0,0,0#farr16,Matthew,Farr,1,0,0,0,0#soh16,Nick,Sohm,1,0,0,0,0#vegdahl,Andrew,Vegdahl,0,0,0,0,0#nuxoll,Steven,Nuxoll,0,0,0,0,0#kin13,Fenne,Kin,0,0,0,0,0#ewedoin20,Howe,Ewe Doin,0,0,0,0,0

Do make sure that number of checkpoints says consistent.
