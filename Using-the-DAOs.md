The DAOs use Google's task API for async requests, which is the same one that Firestore uses.
For documentation, see https://developers.google.com/android/guides/tasks.

## UML
![](https://github.com/CMPUT301W21T04/Crowder/blob/master/doc/uml/dao_uml.jpg)

## Examples

Add listeners:
```java
Task<ArrayList<Experiment>> task = dao.getAllExperiments();

// Same as in class, but rather than `querysnapshot`, you just get `experiment`.
task.addOnSuccessListener(experiments -> {...});
```

Block till the task is done.
Note that this can throw checked exceptions. See [this link](https://developers.google.com/android/reference/com/google/android/gms/tasks/Tasks#await(com.google.android.gms.tasks.Task%3CTResult%3E,%20long,%20java.util.concurrent.TimeUnit)).

```java
try{
    Tasks.await(task);
} catch(Exception e) {
    ...
}

Experiment exp = task.getResult()
```