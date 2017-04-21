### Lucid-extras

**Rdash (balajirrao)**:
create HTML for dashboards based on Rdash-ui

**Email**: create
HTML for responsive emails, similar to MJML

**Tables**: bootstrap
tables based on generics (cassava FromNamedRecord to begin with): `gtable :: (Monad m, FromNamedRecord a) => [a] -> HtmlT m ()`

 

### Dashdo

 

actionable interactive dashboards for predictive analytics

**busy loading**:
a loading spinner should be shown for feedback after a form has been submitted
until it is replaced by the new contents. If using a gif or png, add it to [https://github.com/filopodia/cdn](https://github.com/filopodia/cdn).

**Checkboxes: **checkboxes
for Boolean values are not really going to work with the current scheme. Fix
this. Also make sure radio inputs are working (they may be already)

**Catch runtime errors**: if there is a runtime error, we should catch it and show the
error message to the user on the webpage. Try to preserve the form state using
hidden form.

**Multiple
applications**: waiting on Lucid.Rdash

**layout helpers**:
waiting on Lucid.Rdash

**Cross filtering**:
we want to be able to do something like this: [https://dc-js.github.io/dc.js/](https://dc-js.github.io/dc.js/) - together
with plotlyhs (also in the open repository). We want a bar chart to have
clickable bars, and for these to influence the form state.

**Websockets reload**:
currently, we are checking to see if the form needs to be resubmitted using an
Ajax call every second. Change this to use a web socket instead. This is used
when we are auto recompiling the application with something like entr, and we
want to refresh when a newly compiled server is available. Instead of checking
every second, we should check when the web socket is broken, and then when it
is re-established, check that the UUID has changed; if yes, resubmit the form.

**Further goals**:

·        
GHCJS runner

·        
List view, followed by row expanded view

·        
Actions

·        
Downloadable reports

·        
Composable (nestable)

·        
Proxy to show compile errors

 

Examples:

* Gapminder dataset: [http://www.gapminder.org/tools/](http://www.gapminder.org/tools/) the
dataset is available in Numeric.Datasets.Gapminder in datasets.

* Probability distributions: choose a probability
distribution (normal, gamma etc) and parameters, show histogram of samples.

* Play with stochastic gradient descent: show the
error over training epochs in stochastic gradient descent in logistic
regression, as a function of hyper- parameters and regularisation.

* See shiny examples

 