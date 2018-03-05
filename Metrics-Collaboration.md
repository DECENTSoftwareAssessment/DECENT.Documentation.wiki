### COL.SAL: Same Author as Last

* **Description**: Boolean value set to *true* if the developer that authored the
        target state is the same as the developer that authored the
        source state.

* **Reasoning**: The characteristic accounts for the circumstance in which a
        developer is working on a state of an artifact that they are
        already familiar with as no one else has modified the artifact
        since the last time they worked on it.
* **Specification**: `SAL(s) := author(s) = author(s.previous)`

### COL.ACC: Artifact Collaborator Count  
   
* **Description**: Integer value indicating the number of developers that have worked on
the artifact up to the time of the activity.

* **Reasoning**: The characteristic accounts for the diversity of developers contributing
to an artifact.

* **Specification**: `ACC(s) := ...`