# Scrum Documentation and Process

<div align="center">We will be using the agile development style SCRUM to facilitate development and keep us organized.</div>
<h2 align="center">Product Backlog</h2>
1. **Problem Statement:** We want to optimize the time spent by the highly trained Anti-Fraud Analyst by automating the tasks that don’t require human verification and judgment.

2. **Background:** The list of tasks that the Anti-Fraud Analyst must complete is not small by any measure. Most of those tasks require human verification and judgment as they involve sensitive information. However, there are a few tasks on that list that are quite time consuming and do not require critical thinking. The main concern being, the task of gathering the necessary evidence. The effort required to gather evidence slows the productivity of the Analyst by a large factor. The goal is to, as reliably as possible, automate these few tasks so the Analyst can focus on the others that require careful attention.


3. **System Model Explanation:** (Diagram on last page)After starting the application, the user will be brought to the evidence tab. Once here, the user can insert the attack string, select what documentation they'd like to retrieve, and press the Gather Evidence button to launch the application's main features. It will retrieve the evidence required and display relevant information about the attack to make things as easy for the user as possible. If errors should occur, the user can open the errors menu from the top to submit an error report directly to the development team with complete details about the error (what happened exactly, the attack string, timestamp, user ID, etc...). In the case that issues arise at a later time from the moment the user handles an attack, information as to who handled what and when will be kept in a log which can be accessed via a button at the top of the application. When the user is satisfied with the evidence gathered, they can press the Generate Bundle button to create a zip folder of the evidence on the desktop. If time allows, a browser tab will be added so the user can stay within the program to complete all of their tasks.

4.**Requirements:**
<div>Must Be Done:</div><ul>
 <li>Functional:<ul><b>Phase 1: Barebones (website only)</b>
    <li>Implement CentralOps API</li>
    <li>Save/store documentation<ul>
      <li>Source code</li>
      <li>Registration whois</li>
      <li>Network whois</li>
      <li>Screenshot w/ time & URL stamp</li></ul></li>
    <li>Bundle Files for submission</li>
    <li>Documentation Checkbox functionalities</li>
  </ul><ul><b>Phase 2: UI</b>
    <li>Attack String Parsing<ul>
    <li>Functionality</li>
    <li>(UP FOR DEBATE) multiple/separate attack strings</li></ul></li>
    <li>Site Preview (render the site page itself not the screenshot file)</li>
    <li>Display attack information</li>
    <li>Add additional files to bundle</li>
  </ul><ul><b>Phase 3: Features</b>
    <li>Hosting suggestions</li>
    <li>Hosting method suggestions (hijacked, commercial, etc…)</li>
    <li>Kit suggestions</li>
  </ul>
</li>
<li>Non-Functional:<ul>
    <li>UI Performance<ul>
       <li>UI should be seamless</li></ul></li>
    <li>Site Rendering Error Handling<ul> 
       <li>Make sure it produces an intelligent response to errors like 404 and 403 when attempting to render the site</li></ul></li>
    <li>Central Ops Error Handling<ul>
       <li>If the IP cannot be found, it shouldn’t create a network whois file</li>
       <li>Other errors that I can’t think of right now need to be able to be handled</li></ul></li>
    <li>Performance<ul>
       <li>It has to gather all evidence in a timely manner. Or it risks being not impressive enough to be implemented</li></ul></li>
    <li>UI Testability<ul>
       <li>Make sure UI is testable</li></ul></li>
</li></ul>
Will Be Done If Time Allows<ul>
  <li>Functional: <ul>
    <li>FireFox Browser inlay<ul>
      <li>Add a browser tab which will basically open FireFox inside the program in this tab.</li></ul></li>
    <li>File Preview<ul>
      <li>Add the ability to quickly preview the files that were just acquired.</li></ul></li>
    <li>Built in Error Reports<ul>
      <li>Add a quick, easy, and reliable way for analysts to submit errors that occur.</li></ul></li>
    <li>Attack log<ul>
      <li>Keep a log file of all attacks handled by that analyst through the program for metrics as well as a reference in case something comes up</li>
      <li>Possibly have it be a shared log file that logs all attacks the program handles. So anyone who looks at the log can see who handled what and when. This would help managers handle errors.</li></ul></li>
  </li><li>Non-Functional:<ul>
    <li>Seamless Tab Transitions<ul>
      <li>Make sure all tab transitions are smooth</li></ul></li>
    <li>Smooth Extra Feature Transition<ul>
      <li>Going to and from the attack log and error reports should be smooth</li></ul></li>
</li></ul></ul>
<div>System Model Diagram:</div>
![](http://web.ics.purdue.edu/~nschuma/pictures/Project%20Snoopy%202)
