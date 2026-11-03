# README for dumb-me

## Common

The `Common` library acts as the shared toolbox for the entire Vektor application, providing essential behind-the-scenes plumbing so the rest of the app can function. It handles general background tasks so other parts of the system don't have to reinvent the wheel.

**AI Connection**
It contains a custom connector that allows the app to talk directly to Azure's AI models, powering the AI coaching features without getting tangled in strict, outdated software versions.

**On-the-Fly Data Creation**
It generates code structures automatically while the app is running. This lets the machine learning tools analyze new data without needing a developer to manually write C# blueprints for every single data type.

**Student Statistics**
It includes custom math tools to calculate metrics like median scores and reaction times, helping the system analyze student behavior and cognitive levels.

**Cloud Settings and Utilities**
It translates complicated, nested app configurations into a simple, flat list that Azure cloud servers can easily import. It also provides basic helpers for reading spreadsheet files and creating secure login tokens.


## Common.Web

The `Common.Web` library provides the core plumbing needed to host the Vektor application on the web. It acts as the central hub for receiving student data from the Vektor app and routing it to the right place.

**Traffic Control for Student Data**
When the Vektor app sends student progress data, it hits this library first. The library checks the student's digital ID to see which specific "pipeline" should process their data, then hands it off.

**Smart Data Storage**
Azure, the cloud service used for storage, has a strict rule: it can only save text up to 64 kilobytes at a time. Because student sync data is often much larger than that, this library acts like a clever shredder and taper. It chops large blocks of student data into smaller pieces (`Data0`, `Data1`, `Data2`), saves them to Azure Table Storage, and seamlessly glues them back together when needed.

**Startup Safety Checks**
When the server turns on, this library immediately scans all the complex configuration settings to make sure everything is formatted correctly. If a required setting is missing or wrong, it stops the server from starting up and crashing later.

**Safety Net for Lost Data**
If the library receives data but doesn't recognize where it's supposed to go, it doesn't throw the data away. Instead, it uses a fallback system to capture the raw data and save it directly to Azure Table Storage so it isn't lost.


## Email Services

The `EmailServices` library is a behind-the-scenes tool that allows the Vektor application to send automated emails and use a regular Gmail account to manage email templates.

* **Easy Template Editing**: Instead of requiring software developers to hard-code email layouts, staff members can simply write and format their invitation emails and leave them in a Gmail "Drafts" folder. The system automatically fetches these live drafts, fills in missing details like names or passwords, and sends them out.

* **Spam Prevention**: To ensure emails actually reach teachers' inboxes instead of getting blocked by school spam filters, the tool automatically creates a plain-text backup version of every graphical HTML email.

* **Secure Connection**: It connects to Google's official email systems using modern, secure logins rather than outdated passwords.

* **Known System Bugs**: The code currently has a few technical flaws, including a text-translation glitch that can crash the template reader, a login bug that forces unnecessary re-authentications, and a formatting error that accidentally deletes "CC" and "Bcc" recipients before sending.


## ML.AzureFunction

The `ML.AzureFunction` library is a tiny, self-contained cloud program (a "serverless function") that hosts Vektor's predictive machine learning model.

**Predicting Student Progress**
When a student finishes their first five days of training in the Vektor app, the system needs to predict what their skill level will be after 35 days. The main Vektor server packages up the student's statistics and sends a quick, secure web request to this function.

**Why Keep It Separate?**
The machine learning model uses a specialized tool called "LightGBM," which relies on complex, low-level computer code (C++ binaries) that could potentially crash or consume too much memory. By keeping this prediction tool in its own isolated cloud function:

1. It protects the main web server from crashing if the model runs into an error.

2. Azure only turns the function on and charges for it when it's actively calculating a prediction, saving money and resources when students aren't training.


**How It Works**
When it receives a student's data, the function opens the pre-trained mathematical model (`JuliaMLModel_Reg.zip`), runs the numbers, and sends back a simple response, like `{ "Predicted": 14.32 }`, so the main system can automatically adjust the student's future lessons.

**Current Technical Risks**
The code has a few notable setup flaws, including a commented-out line that prevents the function from actually connecting to Azure when it starts, and an inefficiency where it completely unzips and loads the heavy machine-learning file from scratch every single time a student needs a prediction, rather than keeping it loaded in memory.


##  ML.Helpers

The `ML.Helpers` library is a tiny, zero-dependency piece of code that acts as a shared dictionary for Vektor's machine learning systems.

**The Label Maker**
When predicting student outcomes, the system uses various data points like reaction times or test scores. This library provides digital "labels" (like `[ColumnType(ColumnType.Ignored)]` or `[ColumnType(ColumnType.Label)]`) that developers can stick onto these data points in the code. This tells the machine learning model exactly what each piece of data is, such as which column is the target prediction (the `Label`), which one identifies the student (the `UserId`), and which ones are irrelevant or contain "cheat" information that should be hidden from the test (the `Ignored` columns).

**The Shared Contract**
Because Vektor's machine learning involves a main web server talking to a separate, isolated Azure Function, they need a common language. This library provides the `IMLPredictor` contract, which guarantees that both sides know exactly how to ask for a prediction and how to format the answer, without forcing the main web server to install heavy machine learning software.


## MLTools

The `MLTools` library acts as a universal translator for Vektor's machine learning system.

**The Challenge**
Usually, when you build a machine learning model using Microsoft's tools (ML.NET), it expects you to write strict, hard-coded C# blueprints detailing exactly what the data looks like (e.g., "Column A is a number, Column B is text"). If you change the data slightly during experiments, you have to rewrite and recompile the code.

**The Solution**
`MLTools` completely bypasses this strict requirement. When given a zipped machine learning model and a raw list of student statistics, it automatically opens the model, figures out what data shape the model is expecting, creates the correct C# blueprints *on the fly* while the program is running, and calculates the final prediction.

This allows researchers to experiment with different datasets and models offline without ever having to update the underlying application code.

**Known System Bugs**
There are a couple of notable issues with this translator:

1. **Memory Leak**: Because it builds these blueprints from scratch on every single request and never deletes them, it slowly eats up server memory and could eventually cause the server to crash if it receives too many requests at once.


2. **Classification Bug**: It currently only works properly for "Regression" (predicting a continuous number, like a score). If researchers try to use it for "Classification" (sorting students into categories), it will crash because it expects a single number but receives a list of probabilities instead.


## Organization

The `Organization` library handles the digital representation of the real-world relationships within schools using Vektor. It keeps track of who is who, who belongs where, and who is allowed to see what.

**The Access Web**
Think of it like a strict digital permission tree. When the system creates a "School," it automatically links the school to its "Classes," links classes to "Teachers" and "Students," and links those people to their specific software accounts ("Person"). It automatically figures out what you are allowed to do based on where you sit in this tree. If you are tagged as a `Headmaster`, the system automatically grants you "Write" access down the tree to all teachers and students in your school. If you are a `ClassTeacher`, you only get access to the students in your specific class.

**Saving Complex Relationships**
Because everything is so deeply connected (a teacher points to a class, and the class points right back to the teacher), saving this web of data to a hard drive without causing an infinite loop is tricky. This library solves that by splitting everything into two versions: the "live" version (the connected web) used while the app is running, and a "snapshot" version (flat, simple text) that can be safely saved to a database and carefully rebuilt later.

**Searching with "Code"**
It also includes a specialized search tool built on top of Microsoft's Roslyn code parser. This allows researchers to search for specific groups of students using standard programming logic (like `"GroupA && (GroupB || !104)"`). The library automatically translates that logic into complex database queries to find exactly who they are looking for.

**Known System Bugs**
This library has some serious flaws that need attention:

* **Security Risk:** The search tool mentioned above is vulnerable to "SQL Injection," meaning a malicious user could potentially type harmful code into the search box and trick the database into running it.

* **Missing People:** When the system rebuilds students from the saved "snapshot" version, it forgets to reconnect them to their actual user accounts, and it forgets to load their assignments.

* **Ghost Classes:** If a class is deleted from the database, the system forgets to remove it from the school's live memory, leaving a "ghost" class hanging around.


## Organization.Test

Yes, `Organization.Tests` is strictly a test suite that applies directly to the main `Organization` directory. It is not a separate version of the application; it is a companion project built specifically to validate and test the `Organization` code.

When developing the `Organization` library further, you should absolutely run these tests to ensure everything continues to work correctly. The suite is built as a pure unit and integration test project designed to run automatically in CI/CD pipelines (using the `dotnet test` command) whenever new code is submitted.

It heavily supports a Test-Driven Development (TDD) workflow. In fact, the architectural review explicitly recommends using TDD to fix the current bugs. For example, to fix the issue where deleted classes remain in memory, the mentor suggests uncommenting a currently disabled test assertion first, watching the test fail, and then writing the actual code fix to make that test pass.


## Plugin Module Base

The `PluginModuleBase` library acts as the foundational blueprint for the Vektor web server. Instead of containing the actual working code, it defines a set of strict rules and contracts that all other parts of the system must follow to plug into the server.

**The Blueprint Rules**

1. **The Plugin Rule (`IPluginModule`)**: If developers want to add a new major feature to Vektor, this rule dictates exactly how that feature must introduce itself to the main server when it starts up.


2. **The "Save Everything" Rule (`IDataSink`)**: This contract guarantees that no matter what happens, whenever a student app sends data, the server has a standardized way to save a raw backup copy of that data before processing it.


3. **The Pipeline Rules (`IProcessingMiddleware` & `IProcessingMiddlewarePipelineRepository`)**: Because Vektor runs multiple different neuroscience studies at once, it needs different processing pipelines. These rules define how the system registers those different pipelines (like naming one "Study A" and another "Study B") and how the server dynamically routes an incoming student's data to the correct pipeline.



**Why Use Blueprints?**
By defining these rules in a separate, lightweight folder, the main web server code doesn't need to know the complex inner workings of the neuroscience logic. It just knows how to route data based on the blueprints.

**Known System Bugs**
This library currently has a silent security gap: the `SemVerHelper` blueprint was meant to check the version of the student's mobile app and block them if their app was too old. However, the actual checking logic was commented out by a developer, meaning the system is currently allowing all app versions through without warning.


## Problm Source


