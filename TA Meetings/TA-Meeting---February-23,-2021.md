# Actionable Items:
1. Add map functionality to the UI
2. Finish the UML
3. Track UML changes so we know who does which 

---

## TA Dev Suggestions:
- May want to store location data, etc. in QR code
- User should have a list of experiments it subscribed to. 
    - Recommend Subscribed class for the experiment.
    - In general, make as many abstractions (class, interface) for modularity.

- Have everyone create a pool of ideas and people create UML for that.

## TA Changes:
1. Left Align the experiment names in the list.
2. Add an icon to indicate commenting

3. QR Code Workflow (Missed this, recheck)
4. TA will check if we need to have pass and fail only for QR code bar (???)

5. Need to submit storyboard as 1 PDF. Should have navigation arrows as well. 
  - :star: Recommended: Snapshot of each screen + entire storyboard

6. Experiment should be an interface or at least an abstract class
7. `Manager` not standard -> Maybe `handler` or "util class"
8. Need to document our meetings with wiki.

---

## Clarifications

### Re: Location in Trial
- Can add button in a trial to record location
- Can do textbox, but need autocomplete. 
- Other team is just scrolling on the map and click.
- Lat Lon seems to be the most important.

### Re: Trial vs Experiment
Each event occurrence is a trial.
> Pass -> Trial
> Fail -> Trial
> Pass -> Trial

### Re: User sleeping phone, disconnect, etc... should we auto push?
Up to us. 

### Re: User ID
TA need to check whether app will generate new key on each startup.

