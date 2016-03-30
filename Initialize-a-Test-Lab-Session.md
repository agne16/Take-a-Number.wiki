**Initialize a Lab Session**

Format is:

    checkpointInit#<CourseNumber>,<CourseSection>,<LabNumber>,<NumCheckpoints>#<userId>,<firstName>,<LastName>,<0,0,0,... for number of checkpoints>
    checkpointInit#271,B,02,ComputerScienceLaboratory,5#agne16,Teofilo,Agne,0,0,0,0,0#alconcel16,Micah,Alconcel,0,0,0,0,0

**Initialize the lab layout**

Format is:

    positionInit#<sessionId>#<numLeftRows>,<numLeftCol>,<numRightRows>,<numRightCol>
    positionInit#271B02#4,4,4,3

**Syncing checkpoints**

Format is:

    checkpointSync#<SessionId>#<checkpointList>
    checkpointSync#271B02#agne16,Teofilo,Agne,1,0,0,0,0#alconcel16,Micah,Alconcel,1,1,1,0,0

Do make sure that number of checkpoints says consistent.
