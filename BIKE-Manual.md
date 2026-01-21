# **BIKE Manual**

##### Table of Contents  
* [General notes](#general-notes-on-lab-culture) 
* [Meetings](#meetings-in-the-cluster) 
* [Documents](#documents)
* [Procedures](#procedures)


## General notes on lab culture

This manual is intended as a guide for all members of the BIKE cluster, including undergraduate, graduate, postgraduate and independent researchers. Our aim is to create a rewarding and stimulating environment; you can read more about this on the [BIKE Manifesto](https://github.com/wobc/bikelab/wiki/BIKE-manifesto). This manual is designed to clarify expectations, outline procedures, and document knowledge in a way that promotes transparency, reproducibility, and collaboration. This is a living document, continually evolving with contributions from all lab members to ensure it reflects our collective experience and best practices.

## Meetings in the cluster
We expect all core lab members (i.e., predocs, postdocs and PIs) to actively engage in the cluster’s activities, including labs meetings, journal clubs, and external presentations by lab members. Active participation goes beyond attendance—it involves paying attention, asking questions, and providing constructive comments during the events. BSc and MSc students are also welcome and encouraged to join these activities and to actively participate in them.

### Weekly meetings

There is a weekly cluster meeting in which we discuss our own projects as well as interesting research from other groups in the form of journal clubs. The date and time of these meetings is decided at the beginning of each semester to accommodate the schedules of core cluster members. Please, do not schedule participants or other meetings on the selected time slot (unless absolutely necessary). A log of our past (and a plan for upcoming) meetings is currently maintained by Johannah Voeller and can be found [here](https://docs.google.com/spreadsheets/d/1-djFS-MrGt-ThuWoMwCUDlBgJ4aZ2P8RjFF1kN0kuQs/edit?usp=sharing). As of right now, meetings take place on: 

**BIKE meetings - Fridays from 10.00 to 11.00 am** _at the CIMCYC (room to be determined each week)._

If you are joining the meeting remotely, let other members know so that we can prepare and use the following link https://meet.jit.si/bikelab.

**Friday Projects sessions - Last Friday once a month or every two months approximately from 09.30 am** _at the CIMCYC (TBD)._

In short, this initiative is aimed at developing ideas which do not specifically need to be linked to sb's line of research, but which may help to think of creative projects apart from our daily routine stuff and perhaps result in future side projects.
To learn more about these sessions, check this PDF file: [Friday projects' presentation](https://drive.google.com/file/d/1ME3_oxbIbgH1o3rc_xELjYLuvtblduPZ/view?usp=share_link)

**Attention meetings - Wednesday at 09.00 am** _at the CIMCYC (Seminario 02)._ 

To learn more about these sessions, click on here: [Meetings information](https://docs.google.com/spreadsheets/d/18VagB3S-re-PdXOQAXi8jzf2ViFJCv3UzrIDTyJobyw/edit?gid=0#gid=0)

**Human Brain & Cognition meetings - Fridays at 12.30 am** _at the CIMCYC (Seminario 04)._

To learn more about these sessions, click on here: [Meetings information](https://docs.google.com/spreadsheets/d/1W1WNbBFx1dOHD3_4p-JSlRqrXkRU0cNXEC3s1dGO9cM/edit?gid=0#gid=0)

**Memory & Language meetings information is announced weekly - Fridays at 11.30 am** _at the CIMCYC (TBD)._

Occasionally, a weekly meeting may be cancelled for justified reasons and advance notice will be given.

### Annual Recap Meeting 

**Meeting Purpose and Structure**

The purpose of the meeting is to provide a **structured yet informal opportunity** for students, postdocs, and supervisors to reflect on the past year, plan for the upcoming year, and discuss feedback to ensure the student’s career trajectory aligns with their goals. This is **not a formal evaluation** but a constructive tool to support professional growth and collaboration.


**Structure of the Meeting**

**Preparation: A One-Page Summary by the Student**

Before the meeting, the student prepares a concise, one-page document summarizing their activities and achievements over the past year. This includes:

- **Research Progress:** Projects they contributed to, milestones achieved, and key learnings.
- **Other Activities:** Conferences attended, workshops participated in, and teaching duties.
- **Publications and Outputs:** Papers submitted, accepted, or in progress.
- **Skills Development:** Training or skills gained.
- **Other Contributions:** Outreach activities, collaborations, or other relevant experiences.

The summary should also include a proposed plan for the next year, covering:

- **Goals for research.**
- **Conferences or workshops to attend.**
- **Skills or training to acquire.**
- **Career development milestones.**

**Discussion During the Meeting**

The meeting itself would revolve around:

1. **Reviewing** the achievements and progress documented by the student.
2. **Discussing** the proposed plan for the upcoming year.
3. **Offering feedback** from both sides about what is going well and what could be improved.
4. **Identifying opportunities** for growth or support that the supervisor or institution could provide.

**Outcomes and Follow-Up**

The discussion outcomes can be summarized informally and used as a reference throughout the year. This ensures clarity in expectations and goals, benefiting both the student and the supervisor.

**Benefits**

 **For the Student:**
- Encourages **self-reflection.**
- Helps them articulate their **progress.**
- Ensures alignment with **long-term career goals.**

 **For the Supervisor:**
- Provides a clear overview of the student’s work, aiding in **mentorship and resource planning.**

## Documents

### MRI
MRI screening forms are available under:
`~/BIKE Warehouse/documents/mri`

### Template for project folders structure
Slides: https://drive.google.com/file/d/1Bs2NusrodeIacHREWLb6NA8yw7AgMgLV/view?usp=sharing
README at: https://drive.google.com/drive/folders/14vzc4dFTvG1EYE8c-hCH9qtp8T0c5GfI?usp=sharing

## Procedures
### EEG data transfer
## Uploading EEG study data to NeuroNAS (via Stimulus PC)

This SOP covers the current end-to-end workflow for **getting EEG data off the recording PC**, staging it on the **stimulus PC**, and then **uploading to NeuroNAS**. It also notes the planned future improvement (automatic push from stimulus PC to NeuroNAS).

---

### 1) Prerequisites (one-time setup)

#### A. Network and roles

* **Recording PC** = sender (EEG files originate here)
* **Stimulus PC** = receiver/staging machine (collects EEG + behavioral outputs, then uploads to NeuroNAS)

#### B. NeuroNAS must be mounted on the stimulus PC

NeuroNAS must be mounted **using your own username** on the **stimulus PC** (not the recording PC). This typically appears as a mapped drive (example):

* `Z:\<your_username>\Data` (or another assigned drive letter)

If NeuroNAS is not mounted, you can still push files to the stimulus PC, but you cannot complete the upload step.

---

### 2) Per-researcher setup (copy scripts into your EEG study folder)

Each researcher must keep their own copy of the transfer scripts inside their EEG study folder on the **recording PC**.

1. Go to your EEG data root on the **recording PC**:
   `~/Vision/Raw Files/`
   (In Windows Explorer this is typically under your user folder; keep the same `Vision\Raw Files\...` structure used in the lab.)

2. Create/locate your **study folder** inside `Raw Files`, e.g.:
   `~/Vision/Raw Files/<STUDY_NAME>/`

3. Copy these two files into that **study folder**:

   * the `push_to_stim.bat` wrapper (runs the transfer)
   * the WinSCP `push_to_stim.txt` script (contains the transfer logic)

Both files can be found at '~BIKE_Warehouse/EEG_lab/push_data_to_server'

4. **Edit the `.txt` script** and update the study/session folder name(s) so they match your study naming convention (the folder name you want to transfer).
   Key points:

   * If the local path has spaces (e.g., `Raw Files`), keep it **inside quotes**.
   * The destination should be the stimulus PC’s **Incoming** folder (and usually a study/session subfolder).

5. Save both files. Do not rename commands inside the WinSCP script—only update the folder names/paths you intend to change.

---

### 3) Push EEG data from Recording PC → Stimulus PC (per session)

1. Ensure the stimulus PC is reachable (basic check):

   * From the recording PC, you should be able to reach the stimulus PC’s transfer IP/hostname (per lab setup).

2. On the **recording PC**, navigate to your study folder:

   * `~/Vision/Raw Files/<STUDY_NAME>/`

3. **Run the `.bat` file** (double-click or run from CMD).
   What it does:

   * launches WinSCP in console mode
   * executes the `.txt` WinSCP script
   * pushes the **entire study folder contents** to the stimulus PC under `Incoming`

4. Confirm the files arrived on the **stimulus PC**:

   * Check the target folder under `Incoming` and ensure file counts/sizes are sensible.
   * If your scripts write a log file, review it for “failed” or “skipped” lines after each transfer.

**Operational note:** This workflow is intentionally “push from recording → stimulus” (recording PC initiates the transfer; stimulus PC receives).

---

### 4) Upload from Stimulus PC → NeuroNAS (current method)

After the EEG data is staged on the stimulus PC (and behavioral outputs are available there), upload to NeuroNAS:

1. On the **stimulus PC**, confirm NeuroNAS is mounted under your username (example):

   * `Z:\<your_username>\Data`

2. Copy:

   * **EEG data pulled from the recording PC** (now under the stimulus PC’s `Incoming` destination)
   * **Behavioral output files** generated by the task (typically created on the stimulus PC)
     into the corresponding NeuroNAS folder.

3. Verify upload completion:

   * file counts match expectations
   * spot-check at least one large EEG file opens/exists correctly on NeuroNAS
