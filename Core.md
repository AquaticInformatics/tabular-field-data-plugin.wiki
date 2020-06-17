# Core Details

The Core definition is an abstract class, used to represent some field visit activity which has a comment.

| PropertyName | Required | Description |
|---|---|---|
| Comment | N | Sets the comment on the activity. |
| MergeWithComment <br/> MergeWithComments | N | These properties will be merged with the main comment. |

The `[MergeWithComment]` and `[[MergeWithComments]]` properties can be useful to accumulate comment text from multiple fields.

Some survey-based forms will often use this pattern to create the final comment from many different text input fields.
