---
title: App startup and UI setup
---
This document explains the flow of starting the app and setting up the UI content. It focuses on creating a full-screen user experience by enabling edge-to-edge display, applying the app theme, and initializing the navigation graph to allow smooth screen transitions.

# Starting the app and setting up UI content

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start onCreate"] --> node2["Enable edge-to-edge UI"]
    click node1 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt:31:39"
    node2 --> node3["Set app content with TodoTheme"]
    click node2 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt:33:34"
    node3 --> node4["Setup Todo navigation graph"]
    click node3 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt:35:37"
    node4 --> node5["Finish onCreate"]
    click node4 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt:36:37"
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="31:5:5" line-data="    override fun onCreate(savedInstanceState: Bundle?) {">`onCreate`</SwmToken>"] --> node2["Enable edge-to-edge UI"]
%%     click node1 openCode "<SwmPath>[app/…/todoapp/TodoActivity.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt)</SwmPath>:31:39"
%%     node2 --> node3["Set app content with <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="35:1:1" line-data="            TodoTheme {">`TodoTheme`</SwmToken>"]
%%     click node2 openCode "<SwmPath>[app/…/todoapp/TodoActivity.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt)</SwmPath>:33:34"
%%     node3 --> node4["Setup Todo navigation graph"]
%%     click node3 openCode "<SwmPath>[app/…/todoapp/TodoActivity.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt)</SwmPath>:35:37"
%%     node4 --> node5["Finish <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="31:5:5" line-data="    override fun onCreate(savedInstanceState: Bundle?) {">`onCreate`</SwmToken>"]
%%     click node4 openCode "<SwmPath>[app/…/todoapp/TodoActivity.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt)</SwmPath>:36:37"
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" line="31">

---

Here we start the app by enabling edge-to-edge display for a full-screen look, then set the UI content using Compose. We apply the app theme and call <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="36:1:1" line-data="                TodoNavGraph()">`TodoNavGraph`</SwmToken> to define the navigation structure for the app screens.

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

# Defining navigation and handling screen transitions

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
flowchart TD
    node1["Start TodoNavGraph"]
    click node1 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:47:114"
    node1 --> node2{"Current route?"}
    click node2 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:57:58"
    node2 -->|"Tasks Route"| node3["Display Tasks Screen with user messages"]
    click node3 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:70:80"
    node2 -->|"Statistics Route"| node4["Display Statistics Screen"]
    click node4 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:81:85"
    node2 -->|"Add/Edit Task Route"| node5["Display Add/Edit Task Screen with task ID"]
    click node5 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:86:103"
    node2 -->|"Task Detail Route"| node6["Display Task Detail Screen with task ID"]
    click node6 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:104:113"
    node3 --> node7["User can open navigation drawer"]
    node4 --> node7
    node5 --> node7
    node6 --> node7
    click node7 openCode "app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt:71:79"
    node7 --> node8["End"]
classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;

%% Swimm:
%% %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
%% flowchart TD
%%     node1["Start <SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoActivity.kt" pos="36:1:1" line-data="                TodoNavGraph()">`TodoNavGraph`</SwmToken>"]
%%     click node1 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:47:114"
%%     node1 --> node2{"Current route?"}
%%     click node2 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:57:58"
%%     node2 -->|"Tasks Route"| node3["Display Tasks Screen with user messages"]
%%     click node3 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:70:80"
%%     node2 -->|"Statistics Route"| node4["Display Statistics Screen"]
%%     click node4 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:81:85"
%%     node2 -->|"Add/Edit Task Route"| node5["Display Add/Edit Task Screen with task ID"]
%%     click node5 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:86:103"
%%     node2 -->|"Task Detail Route"| node6["Display Task Detail Screen with task ID"]
%%     click node6 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:104:113"
%%     node3 --> node7["User can open navigation drawer"]
%%     node4 --> node7
%%     node5 --> node7
%%     node6 --> node7
%%     click node7 openCode "<SwmPath>[app/…/todoapp/TodoNavGraph.kt](app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt)</SwmPath>:71:79"
%%     node7 --> node8["End"]
%% classDef HeadingStyle fill:#777777,stroke:#333,stroke-width:2px;
```

<SwmSnippet path="/app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt" line="47">

---

<SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/TodoNavGraph.kt" pos="47:2:2" line-data="fun TodoNavGraph(">`TodoNavGraph`</SwmToken> sets up the app's navigation routes and screens. It defines how to move between screens like tasks list, statistics, and task details. It also manages the drawer state and uses coroutines to open the drawer smoothly when requested from the UI.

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

<SwmToken path="app/src/main/java/com/example/android/architecture/blueprints/todoapp/tasks/TasksScreen.kt" pos="68:2:2" line-data="fun TasksScreen(">`TasksScreen`</SwmToken> uses Scaffold to organize the UI with a top bar, FAB, and snackbar host. It collects UI state from the ViewModel and displays tasks with filtering and refresh. It shows user messages as snackbars and handles external messages via callbacks.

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
