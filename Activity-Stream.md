In this project, the django-activity-stream package has been examined to use the activity-stream feature.

Package: [django-activity-stream](https://django-activity-stream.readthedocs.io/en/latest/)

# Architectural Concept

(https://raw.githubusercontent.com/ossarioglu/SWE574-SWEet_Dewarriors/main/Documents/assets/activity-stream.png)

# Basic Definitions

- Actor The object that performed the activity.

An Object Construct that identifies the entity that performed the activity. An Activity construct MUST have exactly one actor.

Verb. The verb phrase that identifies the action of the activity.

An IRI reference that identifies the action of the activity. This value MUST be an absolute IRI, or a IRI relative to the base IRI of http://activitystrea.ms/schema/1.0/. An Activity construct MUST have exactly one verb.

Action Object. (Optional) The object linked to the action itself.

This Object Construct identifies the primary object of the activity. An Activity construct MUST have exactly one object.

Target. (Optional) The object to which the activity was performed.

The target of an activity is an Object Construct that represents the object to which the activity was performed. The exact meaning of an activity’s target is dependent on the verb of the activity, but will often be the object of the English preposition “to”. For example, in the activity “John saved a movie to his wishlist”, the target of the activity is “wishlist”. The activity target MUST NOT be used to identify an indirect object that is not a target of the activity. An Activity construct MAY have a target but it MUST NOT have more than one.