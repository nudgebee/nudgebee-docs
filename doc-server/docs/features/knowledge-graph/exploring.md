---
sidebar_position: 2
sidebar_label: Explore the Graph
keywords: [knowledge graph, filters, favorites, saved filters, recent filters, search, focus, traversal, level]
---

# Explore the Graph

The Knowledge Graph screen has two parts: the **Filters** panel on the left decides which slice of the graph is loaded, and the canvas on the right draws it. Start broad, narrow with filters, then click through nodes to follow a dependency chain.

![Knowledge Graph walkthrough: navigating from Home to Troubleshoot, opening the Knowledge Graph, narrowing the graph with the Node filter, then using the zoom, fit-to-screen, and drill-down controls](../img/knowledge-graph-navigation.gif)
*Opening the Knowledge Graph, narrowing it with the Node filter, and drilling down*

## Filters

![The Filters panel: the favorites control, Integration, Node Type, Node and Level dropdowns, the Label and Attribute filters, and the Apply Filters and Clear All buttons](../img/knowledge-graph-filters.png)
*The Filters panel*

Choose filters, then click **Apply Filters**. The button stays disabled until something has changed. **Clear All** removes every filter and reloads the whole graph. The ⓘ next to each filter explains it in the app.

| Filter | What it does |
|:---|:---|
| **Integration** | Show only resources owned by the selected integrations: AWS, GCP, Azure and Kubernetes accounts, and GitHub, GitLab and PagerDuty. Users, groups and nodes declared outside any integration are under *Not in a connected integration*. Leave it empty to include every integration. |
| **Node Type** | Show only certain kinds of resource. Each broad type, such as **ComputeInstance**, **Database** or **Workload**, can be expanded to pick only some of its sub-types, for example just **EC2Instance** under ComputeInstance. |
| **Node** | Center the graph on one or more specific resources. Each option shows where it came from, its type, its name, and where it lives (cluster · namespace for Kubernetes, region · VPC for cloud). Typing matches name, cluster, namespace, region and type. |
| **Level** | How many relationship hops to expand out from the selected nodes: **1 - Direct neighbors**, **2 - 2 hops** or **3 - 3 hops**. It only applies when a node is selected. |
| **Label filter** | Match nodes by label, for example `app = checkout`. |
| **Attribute filter** | Match nodes by a property of the resource, for example `namespace = payments`. |

Things worth knowing:

- **Selecting a node clears Integration, Node Type, Label and Attribute.** The node becomes the center of the graph and everything else is reached from it by Level.
- **Once nodes are selected, the Node list narrows to their neighbors,** so you can keep picking the next hop.
- **Several label or attribute conditions must all match** (they are combined with AND). The only comparison is equals.
- **Filtering by role finds only what is tagged with it.** Set the Attribute filter to `role = cache` (or a role you typed yourself) to see resources that have that role, detected or set. A resource whose *type* already means that role, such as an RDS instance, is included only if it also carries the role as a property — ask NuBi to cover both at once. See [Node Roles](./nodes-and-relationships.md#node-roles).
- **Filters reset when you reload the page,** and there is no link that carries them. To come back to one, use [Favorites and recent filters](#favorites-and-recent-filters).

## Favorites and recent filters

**Favorites and recent**, at the top of the Filters panel, brings back a set of filters in one click: the ones you saved with a name, and the last five you used.

![The Favorites and recent menu, with three favorites, Manage favorites, and the last filters applied with how long ago](../img/knowledge-graph-favorites-menu.png)
*Favorites and the last filters, each with a summary of what it selects*

### Save a favorite

1. Choose your filters and click **Apply Filters**.
2. Click **Save**, type a name, and click **Save favorite**.

**Save** stores the filters that are applied, so it stays disabled while the panel has changes you have not applied, when nothing is filtered, and when the filters are already a favorite. Hover it to see why.

Favorites are yours alone: other users, tenant admins included, do not see them. They follow you to any browser, and each tenant has its own list. You can keep up to 25 per tenant, with names of up to 60 characters.

### Load a favorite

Pick one in the menu. It replaces the filters in the panel and reloads the graph, and the button shows its name. **Back** returns to where you were.

If you then change the filters and apply, the panel shows **Changed from** with the favorite's name. Click **Update favorite** to store the new filters under that name, or **Save** to keep them as a new favorite.

![The panel after a loaded favorite was changed: Changed from "Payments in production", with Update favorite](../img/knowledge-graph-favorite-changed.png)
*A favorite that was loaded and then changed*

**Manage favorites**, below the list, renames and deletes them.

Things worth knowing:

- **A whole Node Type keeps growing.** A favorite with every Workload sub-type selected also includes a Workload sub-type that appears later. One with only some sub-types stays with those.
- **Picking an environment saves what is in it.** If your tenant uses environments, the favorite keeps the integrations that were filled in, and does not follow later changes to the environment.
- **Missing items are kept, not dropped.** If a resource or integration in a favorite was deleted, or you can no longer see it, the panel says how many items are not in the graph. Click **Remove it from the filters** (**Remove them…** for several), then **Apply Filters**, to go on without them.

### Last 5 filters

The second half of the menu lists the last five sets of filters you applied or loaded, newest first. Using one again moves it to the top. Clicking through nodes, **Back**, **Forward** and **Clear All** are not recorded. **Clear last filters** empties the list.

They are kept in your browser, for you and the current tenant, so they do not appear on another device. Save the ones you want to keep as favorites.

### Who can use them

| Access | Favorites | Last 5 filters |
|:---|:---|:---|
| Any built-in role that can open the Knowledge Graph, read-only ones included | Load and save | Yes |
| Custom role with read access to the **kg** module for the whole tenant | Load | Yes |
| Custom role with write access to the **kg** module for the whole tenant | Load and save | Yes |
| Custom role limited to specific accounts | No | Yes |

## Search and focus

**Search nodes…** at the top right finds a node among those currently on the canvas. A name that exists in more than one account is shown as `name · account`.

Picking a result enters **focus**: the canvas shows only that node and its direct neighbors, laid out again so they are easy to read. A **Focus: name** banner appears above the canvas; click its × or clear the search to return to the full view.

You can also focus from a node itself with its focus button (tooltip "Focus on this node").


## Click through the graph

Clicking a node makes it the center of the graph: it is added to the **Node** filter, the other filters are cleared, and the graph reloads around it at the current Level. Click one of its neighbors to move one hop further, and so on, to walk a dependency chain one step at a time.

Above the canvas:

- **Path** lists the nodes you have clicked through. NudgeBee fills in any nodes between them on the shortest route, shown with a dashed border. Click a step to go back to it, or its × to remove it. **Details** shows the full path with the relationship between each pair.
- **Back** and **Forward** step through the filter states you have applied in this visit, up to 20.


## Read the canvas

- **Hover a node** to highlight it, its neighbors and the edges between them; everything else fades.
- **Hover an edge** to see the relationship, for example "Runs On".
- **Click an edge** to open its details, and click a node's ⓘ to open the node's details. See [Nodes and Relationships](./nodes-and-relationships.md).
- **Drag** a node to move it, or drag the background to pan.
- **Controls** at the top left zoom in and out, fit the graph to the screen, and lock the canvas.
- **MiniMap** at the bottom right shows an overview of the whole graph and where you are in it. It is hidden on graphs of more than 1,000 nodes.
- When you zoom far out, nodes shrink to dots with short labels so a large graph stays readable.
- **Download** at the top right saves **CSV** (the relationships on screen, or every matching node when the graph is too large to draw) or **Image (PNG)** (up to 500 nodes — filter further or use CSV for more). It is disabled while the graph is loading, after a load error, when the graph is empty, and when an unfiltered graph is over the 1,500-node limit.
- **Hover Relationships** at the top right for a legend of the common relationship types. The full list is in [Nodes and Relationships](./nodes-and-relationships.md#relationship-types).

![Hovering a node highlights it and its connections and fades the rest](../img/knowledge-graph-hover.png)
*Hovering highlights a node's connections*

## Limits and empty states

The canvas draws at most **1,500 nodes**. When the current selection is larger you see **Graph Too Large to Render**, with the number of nodes it contains. Narrow it with Integration, Node Type or Node and apply again.

| You see | It means |
|:---|:---|
| **Building your Knowledge Graph** | The tenant has no graph yet. It appears at the first hourly rebuild after NudgeBee has collected from your first cluster or account. |
| **No nodes match your filters** | The filters exclude everything. Try another node, a broader Level, or **Clear Filters**. |
| **The knowledge graph could not be loaded** | The request failed — this is not an empty result. Click **Retry**. |

## Tips

1. **Start from a node.** Picking one service in **Node** and stepping out with **Level** is faster than filtering the whole tenant down.
2. **Use Node Type for infrastructure questions.** For example, select only VPC and Subnet in one account to see its network layout.
3. **Use focus for busy nodes.** A shared database or gateway can have dozens of neighbors; focus shows them without the rest of the graph.
4. **Save the views you return to.** A favorite such as a service at Level 2 is one click away during an incident.
5. **Check Path when two things look connected.** Its Details view shows exactly which relationships link them.
