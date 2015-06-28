###Facebook Flux
The Facebook Flux is explicit where the mediation code should be placed:

>[...] Nothing outside the store has any insight into how it manages the data for its domain, helping to keep a clear separation of concerns. **Stores have no direct setter methods like setAsRead(), but instead have only a single way of getting new data into their self-contained world — the callback they register with the dispatcher**.

And the Fluxo recommends the just opposite and also removes the dispatcher and I explain why.

On Facebook Flux you need make the routine orchestration calling events on the action creators that are propagated to stores through the dispatchers. If you think, create an action creator that calls events on dispatcher that propagates to stores, beyond of it sounds unnecessary, it's very close that we are doing on Fluxo without that dispatcher bridge, we create the mediation code directly on the "action creator", all you need to do is keep your mediation code as simple as possible. This mindset **makes easy to you find what an action does in a absolute place**. You can say that managing stores with dispatcher is to make easy work with multiple stores, but take a second to think on the unpredictable chains of _waitFor_ that you need to create.

Fluxo wants keep the most great idea from Facbook Flux that is the unidirectional flow and try cut out unnecessary (IMHO) mental models to make the newcommers life more easy.

###Backbone
The other change or notable thing is that stores looks like to Backbone model and collections and it is, but different from the Backbone, stores only hold the state to view and doesn't make any server request, stores on simple terms are a wrapper to "pump up" your literal objects/arrays.