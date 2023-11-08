# Third-party libraries used in this project

## Dash

[Dash](https://dash.plotly.com/) is a Python front-end development framework. In Dash, the basic unit of interactivity is the **callback**, which is usually defined as a Python decorator:

```py
from dash import callback, Input, Output, State

@callback(
    Output('target-component', 'out_property'),
    Input('trigger-component1', 'property1'),
    Input('trigger-component2', 'property2'),
    prevent_initial_call = True  # To skip callback on page load
)
def my_callback(property1, property2):
    # some code here
    return out_property
```

Dash components include:
- basic HTML components in [`dash.html`](https://dash.plotly.com/dash-html-components)
- Dash Core Components in [`dash.dcc`](https://dash.plotly.com/dash-core-components)
- [Dash DataTable](https://dash.plotly.com/datatable) and [Dash AG Grid](https://dash.plotly.com/dash-ag-grid) for displaying tabular data

### Dash Bootstrap Components

Additionally, [Dash Bootstrap Components](https://dash-bootstrap-components.opensource.faculty.ai/) (DBC) is a component library designed for tight integration with the [Bootstrap](https://getbootstrap.com/docs/5.3/) CSS library. A key feature of Bootstrap is the 12-column layout system, which we use in this project to organize display components in the front-end.

Note that for brevity, we always import Dash Bootstrap Components as `dbc` in this project.

In addition to defining components, DBC provides a number of CSS themes in `dbc.themes` and icon sets in `dbc.icons`.

### Multi-page development

If the Dash app (`dash.Dash()`) is defined with `use_pages=True`, then Dash will create a multi-page app using pages defined in the app's `pages_folder`.  Each page in the `pages_folder` should invoke `dash.register_page(__name__, title='The Page Title', path='/path/to/page')` and define a `layout` either as a constant or a function. The exception is for page **templates**, which should declare `path_template=/path/to/template/<template_variable>`, in which case the `layout` function must accept an equal number of parameters to "<>" blocks in the template path.

**NOTE**: it is advised to avoid relative imports for the Dash pages, especially if they are located in a non-default directory.

Finally, since not all components will be always present in the app's layout in a multi-page app, it is advised to declare `suppress_callback_exceptions=True` when initialising the app.

For more information, see: https://dash.plotly.com/urls

### Dash Compose

Dash Compose is a Dash Community extension using decorators and `with` blocks to simplify layout specifications. Instead of declaring (for example):

```py
layout = html.Div(
    children=complex_nested_list,
    id='the_div_id',
    **additional_props
)
```

one can instead use:

```py
from dash_compose import @composition

@composition
def layout():
    with html.Div(id='the_div_id', **additional_props) as ret:
        yield simple_child()
        with complex_child(**child_props):
            yield grandchild1()
            yield grandchild2()
    return ret
```

For more information, see: https://community.plotly.com/t/dash-compose-a-new-package-for-composing-component-layouts/73691

## Plotly

[Plotly](https://plotly.com/python/) is a graphing library from the makers of Dash.  The plots can be inserted into a Dash app using the `dcc.Graph` component.

To quickly set up a plot, it is recommended to use `plotly.express`.  The new `Figure` object can then be customised using `update_layout()`. Alternatively, a blank `Figure` can be created using `plotly.graph_objects_Figure()` and graph elements (traces) can be added with `add_trace()`.  This can be used to combine multiple traces to plot a continuous error band for line data (see https://plotly.com/python/continuous-error-bars/ for examples).

Finally, the `dcc.Graph` component contains properties such as `restyleData` that detect certain user events such as interactions with the legend.  This can be used to create callbacks that show/hide groups of traces at the same time, for example.  See: https://community.plotly.com/t/list-of-currently-visible-traces-on-a-plot-python-3-9-6/55456/2

## Redis and RQ

[Redis](https://redis.io/) is an in-memory data store, which is used in this project to implement a Python [RQ](https://python-rq.org/docs/) job queue.  By default, redis uses port 6379. We use an unaltered Docker container for Redis, specifically [`redis:alpine`](https://hub.docker.com/_/redis) from Docker Hub. To place a job (in this case, a simulation job) on the queue:

```py
from my_module import simulate

# params = ...

REDIS_CONN = redis.Redis(
    host=REDIS_HOST,
    port=REDIS_PORT
)
HPATH_SIM_QUEUE = Queue(name='hpath', connection=REDIS_CONN, default_timeout=3600)
HPATH_SIM_QUEUE.enqueue(simulate, **params)
```
### Pandas and openpyxl

[Pandas](https://pandas.pydata.org/) and [openpyxl](https://openpyxl.readthedocs.io/) are libraries for working with tabular data. Pandas deals with dataframes, while openpyxl provides an interface for reading Excel `.xlsx` files.

## Pydantic and dacite

[Pydantic](https://docs.pydantic.dev/latest/) provides dataclass frameworks for data validation. On the other hand, [dacite](https://github.com/konradhalas/dacite) converts `dict`s into Python native [`dataclass`](https://docs.python.org/3.11/library/dataclasses.html) type, but does not perform data validation.

## salabim

[salabim](https://www.salabim.org/manual/) is a discrete-event simulation library. To run a simulation, an `Environment` is populated with `Resources`, which are interacted with by `Components` using their defined processes.  An advantage of salabim over the main alternative Python DES library, SimPy, is the inclusion of built-in `Monitors` for resources, stores and queues.

Newer versions of salabim have migrated from using Python generators to [`greenlet`](https://greenlet.readthedocs.io/en/latest/)s by default, thus avoiding the need to use the `yield` keyword when a process yields control to the event scheduler, i.e., when waiting for an event.
