---
sidebar_position: 2
sidebar_label: Explore the Graph
keywords: [knowledge graph, filters, saved filters, default view, recent filters, search, focus, traversal, distance from node, full screen]
---

# Explore the Graph

The Knowledge Graph screen has two parts: the **Filters** panel on the left decides which slice of the graph is loaded, and the graph on the right draws it, with a toolbar above it. Start broad, narrow with filters, then click through nodes to follow a dependency chain. Save the views you come back to, and make one your **Default** so the graph opens on it.

![Knowledge Graph walkthrough: navigating from Home to Troubleshoot, opening the Knowledge Graph, narrowing the graph with the Node filter, then using the zoom, fit-to-screen, and drill-down controls](../img/knowledge-graph-navigation.gif)
*Opening the Knowledge Graph, narrowing it with the Node filter, and drilling down*

## Filters

![The Filters panel: Integration, Node Type, Node, the Distance from node toggle, the Label and Attribute filters, and the Apply Filters and Clear All buttons](../img/knowledge-graph-filters.png)
*The Filters panel*

Choose filters, then click **Apply Filters**. The button stays disabled until something has changed. **Clear All** removes every filter and reloads the whole graph. The ⓘ next to each filter explains it in the app.

| Filter | What it does |
|:---|:---|
| **Environment** | Shown only if your tenant uses environments. Fills **Integration** with everything in the environments you pick. Connections to anything outside them are not shown. Changing **Integration** afterwards clears it. |
| **Integration** | Show only resources owned by the selected integrations: AWS, GCP, Azure, Kubernetes and Self-Hosted (VM) accounts, and GitHub, GitLab, Bitbucket and PagerDuty. Users, groups and nodes declared outside any integration are under *Not in a connected integration*. Leave it empty to include every integration. |
| **Node Type** | Show only certain kinds of resource. Each broad type, such as **ComputeInstance**, **Database** or **Workload**, can be expanded to pick only some of its sub-types, for example just **EC2Instance** under ComputeInstance. |
| **Node** | Center the graph on one or more specific resources. Each option shows where it came from, its type, its name, and where it lives (cluster · namespace for Kubernetes, region · VPC for cloud). Typing matches name, cluster, namespace, region and type. |
| **Distance from node** | How many connections out from the selected nodes to show: **1 hop** (direct neighbors only), **2 hops** or **3 hops**. Hover a choice for what it means. It only applies when a node is selected. |
| **Label filter** | Match nodes by label, for example `app = checkout`. |
| **Attribute filter** | Match nodes by a property of the resource, for example `namespace = payments`. |

Once applied, the Integration, Node Type, Label and Attribute filters are listed as chips in an **Applied** row above the graph. Click a chip's × to remove that filter and reload the graph.

Things worth knowing:

- **Selecting a node clears Integration, Node Type, Label and Attribute.** The node becomes the center of the graph and everything else is reached from it by **Distance from node**.
- **Once nodes are selected, the Node list narrows to their neighbors,** so you can keep picking the next hop.
- **Several label or attribute conditions must all match** (they are combined with AND). The only comparison is equals.
- **A self-hosted VM and its cloud instance are one machine.** Selecting either in **Node** shows both, and the distance counts from both, so 1 hop already reaches what runs on the machine. Filtering by a Self-Hosted (VM) **Integration** shows only its VM nodes; pick one in **Node** to see its cloud instance. See [Self-hosted VMs](./nodes-and-relationships.md#self-hosted-vms).
- **Filtering by role finds only what is tagged with it.** Set the Attribute filter to `role = cache` (or a role you typed yourself) to see resources that have that role, detected or set. A resource whose *type* already means that role, such as an RDS instance, is included only if it also carries the role as a property — ask NuBi to cover both at once. See [Node Roles](./nodes-and-relationships.md#node-roles).
- **Filters are not in the page's link.** When you reload, the graph opens on your [Default](#default-view) if you set one. To come back to other filters, use [Saved filters](#saved-filters).

## Saved filters

The **Saved filters** menu, at the left of the toolbar above the graph, brings back a set of filters in one click. It has three parts:

- **Default** — the view the graph opens on, if you chose one.
- **Saved** — the filters you saved with a name, with **Manage** to rename and delete them.
- **Recent** — the last five sets of filters you applied, with how long ago.

![The Saved filters menu: a Default view, saved filters, and the recent filters with how long ago](../img/knowledge-graph-favorites-menu.png)
*Saved filters, each with a summary of what it selects*

### Save a view

1. Choose your filters and click **Apply Filters**.
2. Click **Save view** in the toolbar. The name starts as a summary of the filters; type your own, and click **Save filter**. Tick **Default** to also open the graph on this view from now on.

**Save view** stores the filters that are applied. It appears only when something is filtered and those filters are not already saved. It is disabled once you have 25 saved filters; hover it to see why.

Saved filters are yours alone: other users, tenant admins included, do not see them. They follow you to any browser, and each tenant has its own list. You can keep up to 25 per tenant, with names of up to 60 characters, and no two with the same name.

### Open a saved filter

Pick one in the menu. It replaces the filters in the panel and reloads the graph, and the menu button shows **Saved:** and its name. **Back** returns to where you were.

If you then change the filters and apply, the button adds **· edited** and a notice above the graph says **You changed "*name*"**. Click **Save changes** to store the new filters under that name, or **Save as new** to keep them as another saved filter.

![The notice after a saved filter was changed: You changed "Payments in production", with Save changes and Save as new](../img/knowledge-graph-favorite-changed.png)
*A saved filter that was opened and then changed*

**Manage**, in the menu's Saved heading, opens **Manage saved filters**, where you rename and delete them. Deleting one does not change the filters you have applied.

### Default view

Your Default is the view the graph opens on whenever you come to the Knowledge Graph. You have at most one per tenant. It is listed first in the menu, and the menu button shows a **Default** badge while it is applied.

- **Set it** by ticking **Default** when you save a view, or by hovering a saved filter in the menu and clicking **Set as default**. A new Default replaces the old one.
- **Remove it** by hovering it in the menu's Default section and clicking **Remove default**. The filter stays in Saved. Deleting the filter also removes it as your Default.

Without a Default, the graph opens unfiltered. If it holds more than 1,500 items, too many to draw, it opens on the last filters you applied instead, or shows [Choose where to start](#limits-and-empty-states) if there are none.

### Recent filters

The Recent part of the menu lists the last five sets of filters you applied or opened, newest first. Using one again moves it to the top. Clicking through nodes, **Back**, **Forward** and **Clear All** are not recorded. **Clear recent** empties the list.

Hover a recent filter to keep it: the star saves it to Saved filters, and **Set as default** saves it as your Default. Both ask for a name first.

Recent filters are kept in your browser, for you and the current tenant, so they do not appear on another device.

Things worth knowing:

- **A whole Node Type keeps growing.** A saved filter with every Workload sub-type selected also includes a Workload sub-type that appears later. One with only some sub-types stays with those.
- **Picking an environment saves what is in it.** A saved filter keeps the integrations the environment filled in, and does not follow later changes to the environment.
- **Missing items are kept, not dropped.** If a resource or integration in a saved filter was deleted, or you can no longer see it, the Filters panel says how many items are not in the graph. Click **Remove it from the filters** (**Remove them…** for several), then **Apply Filters**, to go on without them.

### Who can use them

| Access | Saved filters and Default | Recent filters |
|:---|:---|:---|
| Any built-in role that can open the Knowledge Graph, read-only ones included | Open, save and set a Default | Yes |
| Custom role with read access to the **kg** module for the whole tenant | Open | Yes |
| Custom role with write access to the **kg** module for the whole tenant | Open, save and set a Default | Yes |
| Custom role limited to specific accounts | No | Yes |

## Search and focus

**Search nodes…** at the top right finds a node among those currently on the graph. A name that exists in more than one account is shown as `name · account`.

Picking a result enters **focus**: the graph shows only that node and its direct neighbors, laid out again so they are easy to read. A **Focus: name** banner appears above the graph; click its × or clear the search to return to the full view.

You can also focus from a node itself with its focus button (tooltip "Focus on this node").


## Click through the graph

Clicking a node makes it the center of the graph: it is added to the **Node** filter, the other filters are cleared, and the graph reloads around it at the current **Distance from node**. Click one of its neighbors to move one hop further, and so on, to walk a dependency chain one step at a time.

Above the graph:

- **Path** lists the nodes you have clicked through. NudgeBee fills in any nodes between them on the shortest route, shown with a dashed border. Click a step to go back to it, or its × to remove it. **Details** shows the full path with the relationship between each pair.
- **Back** and **Forward**, at the left of the toolbar, step through the filter states you have applied in this visit, up to 20. Each appears once there is somewhere to go.


## Read the graph

- **Hover a node** to highlight it, its neighbors and the edges between them; everything else fades.
- **Hover an edge** to see the relationship, for example "Runs On".
- **Click an edge** to open its details, and click a node's ⓘ to open the node's details. See [Nodes and Relationships](./nodes-and-relationships.md).
- **Drag** a node to move it, or drag the background to pan.
- **Zoom** with the controls at the bottom left: **−** and **+**, or drag the slider between them.
- **Full screen**, the last of those controls, shows only the graph. Leave it with **Exit full screen** at the bottom, or press Esc. Opening a node's or edge's details also leaves full screen.
- **MiniMap** at the bottom right shows an overview of the whole graph and where you are in it. It is hidden on graphs of more than 1,000 nodes.
- When you zoom far out, nodes shrink to dots with short labels so a large graph stays readable.
- **Download** at the top right saves **CSV** (the relationships on screen, or every matching node when the graph is too large to draw) or **Image (PNG)** (up to 500 nodes — filter further or use CSV for more). It is disabled while the graph is loading, after a load error, when the graph is empty, and when an unfiltered graph is over the 1,500-node limit.
- **Hover Relationships** at the top right for a legend of the common relationship types. The full list is in [Nodes and Relationships](./nodes-and-relationships.md#relationship-types).

![Hovering a node highlights it and its connections and fades the rest](../img/knowledge-graph-hover.png)
*Hovering highlights a node's connections*

## Limits and empty states

The graph draws at most **1,500 nodes**. When the current selection is larger, you see **Choose where to start** with how many items it holds. Click one of up to six integrations, or one of your saved filters, to start from there, or narrow the selection with the filters and apply again.

| You see | It means |
|:---|:---|
| **Building your Knowledge Graph** | The tenant has no graph yet. It appears at the first hourly rebuild after NudgeBee has collected from your first cluster or account. |
| **No nodes match your filters** | The filters exclude everything. Try another node, a larger **Distance from node**, or **Clear Filters**. |
| **The knowledge graph could not be loaded** | The request failed — this is not an empty result. Click **Retry**. |

## Tips

1. **Start from a node.** Picking one service in **Node** and stepping out with **Distance from node** is faster than filtering the whole tenant down.
2. **Use Node Type for infrastructure questions.** For example, select only VPC and Subnet in one account to see its network layout.
3. **Use focus for busy nodes.** A shared database or gateway can have dozens of neighbors; focus shows them without the rest of the graph.
4. **Save the views you return to.** A saved filter such as a service at 2 hops is one click away during an incident, and the one you use most can be your Default.
5. **Check Path when two things look connected.** Its Details view shows exactly which relationships link them.
