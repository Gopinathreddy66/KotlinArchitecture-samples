---
title: Main Activity UI Initialization
---
This document describes how the main activity initializes the app's user interface. It enables immersive edge-to-edge display, applies the app theme, and sets up the navigation graph to manage screen transitions and user navigation.

# Starting the UI setup in the main activity

This section initializes the main activity's user interface by enabling immersive edge-to-edge display and setting up the app's theme and navigation graph.

<SwmSnippet path="/app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" line="31">

---

Here we start the UI setup in the main activity. TodoActivity.onCreate enables edge-to-edge display for immersive UI, then sets the Compose content with <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="35:1:1" line-data="            TodoTheme {">`TodoTheme`</SwmToken> for consistent styling and <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="36:1:1" line-data="                TodoNavGraph()">`TodoNavGraph`</SwmToken> to define the app's navigation and screens.

```kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            TodoTheme {
                TodoNavGraph()
            }
        }
    }
```

---

</SwmSnippet>

# Defining navigation and drawer management

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start TodoNavGraph setup"] --> node2{"Current route?"}
    click node1 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:47:114"
    node2 -->|"Tasks Route"| node3["Show Tasks Screen"]
    click node2 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:57:80"
    node3 -->|"Add Task clicked"| node5["Navigate to Add/Edit Task Screen"]
    click node3 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:75:79"
    node3 -->|"Task clicked"| node6["Navigate to Task Detail Screen"]
    click node5 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:87:103"
    node6 -->|"Edit Task clicked"| node5
    click node6 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:104:113"
    node6 -->|"Back clicked"| node3
    node5 -->|"Task updated"| node3
    node5 -->|"Back clicked"| node3
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="36:1:1" line-data="                TodoNavGraph()">`TodoNavGraph`</SwmToken> setup"] --> node2{"Current route?"}
%%     click node1 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:47:114"
%%     node2 -->|"Tasks Route"| node3["Show Tasks Screen"]
%%     click node2 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:57:80"
%%     node3 -->|"Add Task clicked"| node5["Navigate to Add/Edit Task Screen"]
%%     click node3 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:75:79"
%%     node3 -->|"Task clicked"| node6["Navigate to Task Detail Screen"]
%%     click node5 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:87:103"
%%     node6 -->|"Edit Task clicked"| node5
%%     click node6 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:104:113"
%%     node6 -->|"Back clicked"| node3
%%     node5 -->|"Task updated"| node3
%%     node5 -->|"Back clicked"| node3
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

This section defines the navigation graph and drawer management for the Todo app, handling screen transitions and drawer UI across main screens.

| Category       | Rule Name                   | Description                                                                                                                      |
| -------------- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Business logic | Default start destination   | The navigation must start at the Tasks screen by default unless another start destination is specified.                          |
| Business logic | Add task navigation         | Selecting 'Add Task' from the Tasks screen navigates the user to the Add/Edit Task screen with a title indicating task addition. |
| Business logic | Task detail navigation      | Clicking a task in the Tasks screen navigates to the Task Detail screen showing task details.                                    |
| Business logic | Edit task navigation        | Editing a task from the Task Detail screen navigates to the Add/Edit Task screen with the task ID and an edit title.             |
| Business logic | Post task update navigation | After adding or editing a task, the app navigates back to the Tasks screen and shows a result message indicating success.        |
| Business logic | Task deletion navigation    | Deleting a task from the Task Detail screen navigates back to the Tasks screen and shows a deletion success message.             |
| Business logic | Drawer accessibility        | The drawer UI must be accessible from the Tasks and Statistics screens via an open drawer action.                                |
| Business logic | User message snackbar       | User messages related to task operations must be displayed as snackbars on the Tasks screen and cleared after display.           |
| Business logic | Task filtering              | Filtering options on the Tasks screen allow users to view all tasks, only active tasks, or only completed tasks.                 |
| Business logic | Clear completed tasks       | Clearing completed tasks removes them from the task list and updates the UI accordingly.                                         |

<SwmSnippet path="/app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt" line="47">

---

<SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt" pos="47:2:2" line-data="fun TodoNavGraph(">`TodoNavGraph`</SwmToken> sets up the navigation graph with composable destinations for tasks, statistics, add/edit task, and task detail screens. It wraps main screens in <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt" pos="71:1:1" line-data="            AppModalDrawer(drawerState, currentRoute, navActions) {">`AppModalDrawer`</SwmToken> to manage the drawer UI and handles navigation arguments and actions for screen transitions.

```kotlin
fun TodoNavGraph(
    modifier: Modifier = Modifier,
    navController: NavHostController = rememberNavController(),
    coroutineScope: CoroutineScope = rememberCoroutineScope(),
    drawerState: DrawerState = rememberDrawerState(initialValue = DrawerValue.Closed),
    startDestination: String = TodoDestinations.TASKS_ROUTE,
    navActions: TodoNavigationActions = remember(navController) {
        TodoNavigationActions(navController)
    }
) {
    val currentNavBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = currentNavBackStackEntry?.destination?.route ?: startDestination

    NavHost(
        navController = navController,
        startDestination = startDestination,
        modifier = modifier
    ) {
        composable(
            TodoDestinations.TASKS_ROUTE,
            arguments = listOf(
                navArgument(USER_MESSAGE_ARG) { type = NavType.IntType; defaultValue = 0 }
            )
        ) { entry ->
            AppModalDrawer(drawerState, currentRoute, navActions) {
                TasksScreen(
                    userMessage = entry.arguments?.getInt(USER_MESSAGE_ARG)!!,
                    onUserMessageDisplayed = { entry.arguments?.putInt(USER_MESSAGE_ARG, 0) },
                    onAddTask = { navActions.navigateToAddEditTask(R.string.add_task, null) },
                    onTaskClick = { task -> navActions.navigateToTaskDetail(task.id) },
                    openDrawer = { coroutineScope.launch { drawerState.open() } }
                )
            }
        }
        composable(TodoDestinations.STATISTICS_ROUTE) {
            AppModalDrawer(drawerState, currentRoute, navActions) {
                StatisticsScreen(openDrawer = { coroutineScope.launch { drawerState.open() } })
            }
        }
        composable(
            TodoDestinations.ADD_EDIT_TASK_ROUTE,
            arguments = listOf(
                navArgument(TITLE_ARG) { type = NavType.IntType },
                navArgument(TASK_ID_ARG) { type = NavType.StringType; nullable = true },
            )
        ) { entry ->
            val taskId = entry.arguments?.getString(TASK_ID_ARG)
            AddEditTaskScreen(
                topBarTitle = entry.arguments?.getInt(TITLE_ARG)!!,
                onTaskUpdate = {
                    navActions.navigateToTasks(
                        if (taskId == null) ADD_EDIT_RESULT_OK else EDIT_RESULT_OK
                    )
                },
                onBack = { navController.popBackStack() }
            )
        }
        composable(TodoDestinations.TASK_DETAIL_ROUTE) {
            TaskDetailScreen(
                onEditTask = { taskId ->
                    navActions.navigateToAddEditTask(R.string.edit_task, taskId)
                },
                onBack = { navController.popBackStack() },
                onDeleteTask = { navActions.navigateToTasks(DELETE_RESULT_OK) }
            )
        }
    }
}
```

---

</SwmSnippet>

<SwmSnippet path="/app/src/main/java/com/example/android/architecture/blueprints/todoapp/tasks/TasksScreen.kt" line="68">

---

<SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/tasks/TasksScreen.kt" pos="68:2:2" line-data="fun TasksScreen(">`TasksScreen`</SwmToken> uses Scaffold to structure the UI with a top bar for filtering and refreshing, a floating action button for adding tasks, and a snackbar host for messages. It collects UI state from the ViewModel and displays tasks with <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/tasks/TasksScreen.kt" pos="99:1:1" line-data="        TasksContent(">`TasksContent`</SwmToken>, handling clicks and completion changes. Snackbar messages show user feedback, and external messages trigger ViewModel updates and callbacks.

```kotlin
fun TasksScreen(
    @StringRes userMessage: Int,
    onAddTask: () -> Unit,
    onTaskClick: (Task) -> Unit,
    onUserMessageDisplayed: () -> Unit,
    openDrawer: () -> Unit,
    modifier: Modifier = Modifier,
    viewModel: TasksViewModel = hiltViewModel(),
    snackbarHostState: SnackbarHostState = remember { SnackbarHostState() }
) {
    Scaffold(
        modifier = modifier.fillMaxSize(),
        snackbarHost = { SnackbarHost(snackbarHostState) },
        topBar = {
            TasksTopAppBar(
                openDrawer = openDrawer,
                onFilterAllTasks = { viewModel.setFiltering(ALL_TASKS) },
                onFilterActiveTasks = { viewModel.setFiltering(ACTIVE_TASKS) },
                onFilterCompletedTasks = { viewModel.setFiltering(COMPLETED_TASKS) },
                onClearCompletedTasks = { viewModel.clearCompletedTasks() },
                onRefresh = { viewModel.refresh() }
            )
        },
        floatingActionButton = {
            SmallFloatingActionButton(onClick = onAddTask) {
                Icon(Icons.Filled.Add, stringResource(id = R.string.add_task))
            }
        }
    ) { paddingValues ->
        val uiState by viewModel.uiState.collectAsStateWithLifecycle()

        TasksContent(
            loading = uiState.isLoading,
            tasks = uiState.items,
            currentFilteringLabel = uiState.filteringUiInfo.currentFilteringLabel,
            noTasksLabel = uiState.filteringUiInfo.noTasksLabel,
            noTasksIconRes = uiState.filteringUiInfo.noTaskIconRes,
            onRefresh = viewModel::refresh,
            onTaskClick = onTaskClick,
            onTaskCheckedChange = viewModel::completeTask,
            modifier = Modifier.padding(paddingValues)
        )

        // Check for user messages to display on the screen
        uiState.userMessage?.let { message ->
            val snackbarText = stringResource(message)
            LaunchedEffect(snackbarHostState, viewModel, message, snackbarText) {
                snackbarHostState.showSnackbar(snackbarText)
                viewModel.snackbarMessageShown()
            }
        }

        // Check if there's a userMessage to show to the user
        val currentOnUserMessageDisplayed by rememberUpdatedState(onUserMessageDisplayed)
        LaunchedEffect(userMessage) {
            if (userMessage != 0) {
                viewModel.showEditResultMessage(userMessage)
                currentOnUserMessageDisplayed()
            }
        }
    }
}
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBS290bGluQXJjaGl0ZWN0dXJlLXNhbXBsZXMlM0ElM0FHb3BpbmF0aHJlZGR5NjY=" repo-name="KotlinArchitecture-samples"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
