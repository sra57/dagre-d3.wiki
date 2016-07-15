This fork of [dagre-d3](https://github.com/cpettitt/dagre-d3/wiki) adds the ability to reposition the outgoing edges of nodes into a specified number of "categories." This is achieved by extra configuration options for the graph, edges, and nodes. The existing configuration options can be found [here](https://github.com/cpettitt/dagre/wiki#configuring-the-layout).


# Additional Configuration Options

Object | Attribute              | Default | Description
------ | ---------------------- | ------- | --------------------
graph  | categoriesPaddingLeft  | 0       | The left padding for the categories at the bottom of the nodes.
graph  | categoriesPaddingRight | 0       | The left padding for the categories at the bottom of the nodes.
graph  | recursivesep           | 50      | The margin of a recursive edge.
node   | numberOfCategories     | --      | The number of edge categories for the node.
edge   | categoryIndex          | --      | The index of the category this edge belongs to.

An edge will be re-positioned into a category if the source node has the property `numberOfCategories` set to a number greater than zero and the edge has the property `categoryIndex` set to a number greater than or equal to 0 and less than the value of `numberOfCategories` on the source node.

Since the only information provided is the number of categories on a node and the index of the category for the edge, the categories are given equal width.


# Example:

* **Node**: `numberOfCategories` = 3
* **Edges**:
    + a: `categoryIndex` = 1
    + b: `categoryIndex` = 2
    + c: `categoryIndex` = 1

```
 -------------------------------------------------------------------------------------------------------------------
|                                                                                                                   |
|                                                      {Node}                                                       |
|                                                                                                                   |
 -------------------------------------------------------------------------------------------------------------------
| <-- categoriesPaddingLeft --> |   Category 1   |   Category 2   |   Category 3   | <-- categoriesPaddingRight --> |
 -------------------------------------------------------------------------------------------------------------------
                                                      |      |             |
                                                      |      |             |
                                                    a |      | c           | b
                                                      |      |             |
                                                      |      |             |
                                                      |      |             |
```