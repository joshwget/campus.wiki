## Simple Status

```
{
  "type": "STATUS",
  "poster": {
    "name": "Josh Curl"
  },
  "time": "36 mins",
  "text": "Simple status",
  "comment_count": 12,
  "reaction_count": 100,
  "reaction_types": [
    "LIKE",
    "LOVE",
    "WOW",
    "HAHA",
    "SAD",
    "ANGRY",
    "THANKFUL"
  ]
}
```

## Added a new photo

```
{
  "type": "ADD_PHOTO"
  "poster": {
    "name": "Josh Curl"
  },
  "time": "36 mins",
  "caption": "Photo caption",
  "photo_url": "https://...",
  "comment_count": 12,
  "reaction_count": 3,
  "reaction_types": [
    "LIKE"
  ]
}
```

## Going to an event

```
{
  "type": "GOING_EVENT"
  "poster": {
    "name": "Josh Curl"
  },
  "time": "36 mins",
  "event": {
    "name": "High Pulp and Shakewell",
    "time": "FRI, APR 20 AT 7:30 PM",
    "location": "The Royal Room"
  }
  "comment_count": 0,
  "reaction_count": 0,
  "reaction_types": []
}
```

## Shared a link

## Shared a link to the group

## Shared a page's photo

## Shared a page's post to a group

## Interested in an event

## Likes a page

## Posted in a group (is this the same as a status?)

## Unknown

```
{
  "type": "UNKNOWN",
  "raw_text": "..."
}
```