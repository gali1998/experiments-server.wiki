## API

### Save data request
- url /
- method POST
body must include:
- participant_info with participant_id
- non empty trials array
- experiment_info with experimenter_name and experiment_name

- request body example:
requrst body example: 
```json
{
    "data": {
	"participant_info": {
		"participant_id": "12347",
		"gender": "male",
		"handness": "left"
	},
	"time": "11/8/2020 14:34:00",
	"headers": ["image_name", "time_in_ms", "condition", "participant_answer"],
	"trials": [
		{
			"image_name": "image1.jpg",
			"time_in_ms": "200",
			"condition": "old",
			"participant_answer": "yes"
		},
		{
			"image_name": "image2.jpg",
			"time_in_ms": "460",
			"condition": "new",
			"participant_answer": "yes"
		},
		{
			"image_name": "image3.jpg",
			"time_in_ms": "780",
			"condition": "old",
			"participant_answer": "no"
		}
	],
	"experiment_info": {
		"experimenter_name": "Israel Israeli1",
                "experiment_name": "Recognition_TestStage1"
	},
    "others":{}
}
}
```

## Get participant trials in an experiment
- url /getParticipantTrials/:experimenterName/:experimentName/:participantId
- method GET
params:
- experimenter name
- experiment name
- participant id

## Get participant data as an excel objects
Excel object is an object that contains a headers array and a lines array
This request returns an array of excel object, each object can be written to an excel file
- url: /getParticipsntsDataForExcel/:experimenterName/:experimentName
- method POST
- params: experiemnter name and experiment name
- recieves an array of participant ids in the request body
- example of body:
```json
{
    "participant_ids": [12345, 12346]
}
```

## Get a unified excel object of many participants
Excel object is an object that contains a headers array and a lines array
This request returns one excel object that includes many participants
- url /getUnifiedParticipantsData/:experimenterName/:experimentName
- params: experiemnter name and experiemnt name
- recieves an array of participant ids in the request body
- example of body:
```json
{
    "participant_ids": [12345, 12346]
}
```
## Get all experiemnters
This request returns a list of all the existing experimenters (the names of all the folders in the main data directory)
- url /getAllExperimenters
- method GET

## Get all experiments of an exparimenter
This request returns the names of all the directories within the experimenter's directory
- url /getExperimenterFolder/:experimenterName
- method GET

## Is alive
This request returns "ani sheled" if the service is running
- url /isAlive
- method GET

