<h1>CakePhp-2.0-pagination-search </h2>

Filtering and basic search on paginated lists baked with cakephp. The principle is quite simple, we need a form with some few inputs or selects (our filters), and pass those parameters to the $paginate variable on the controller.

We need to have those filter parameters on the url because if we only work with POST parameters we will lose all of our filters as soon as we change the page, obviously because our pagination numbers are just links. So the first thing to do is to transform the POST sended by the form into named parameters. We could (maybe) set the form method attribute to “get” but I prefer not to, because we could end up with urls that have both named parameters and GET parameters. Witch looks ugly “/test/page:1/sort:title/?parameter=value”
The Data-model

It’s a simple model to paginate a list of movies by the genre or the director. It will include a basic search on the title and description of the movie

<a href="http://ajithgopi.com/thirukurals">Live demo : http://ajithgopi.com/thirukurals</a>
<br/><br/>
Detailed  documentation available here:<a href="http://ajithgopi.com/pages/view/12">http://ajithgopi.com/pages/view/12</a>

<h3>The View (index.ctp)</h3>


<pre class="prettyprint prettyprinted"><span class="pln">	</span><span class="tag">&lt;div</span><span class="pln"> </span><span class="atn">class</span><span class="pun">=</span><span class="atv">"filters"</span><span class="tag">&gt;</span><span class="pln">
		</span><span class="tag">&lt;h3&gt;</span><span class="pln">Filters</span><span class="tag">&lt;/h3&gt;</span><span class="pln">
		</span><span class="pun">&lt;?</span><span class="pln">php
		</span><span class="com">// The base url is the url where we'll pass the filter parameters</span><span class="pln">
		$base_url </span><span class="pun">=</span><span class="pln"> array</span><span class="pun">(</span><span class="str">'controller'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'movies'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'action'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'index'</span><span class="pun">);</span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="pln">create</span><span class="pun">(</span><span class="str">"Filter"</span><span class="pun">,</span><span class="pln">array</span><span class="pun">(</span><span class="str">'url'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> $base_url</span><span class="pun">,</span><span class="pln"> </span><span class="str">'class'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'filter'</span><span class="pun">));</span><span class="pln">
		</span><span class="com">// add a select input for each filter. It's a good idea to add a empty value and set</span><span class="pln">
		</span><span class="com">// the default option to that.</span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="pln">input</span><span class="pun">(</span><span class="str">"genre_id"</span><span class="pun">,</span><span class="pln"> array</span><span class="pun">(</span><span class="str">'label'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'Genre'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'options'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> $genres</span><span class="pun">,</span><span class="pln"> </span><span class="str">'empty'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'-- All genres --'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'default'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">''</span><span class="pun">));</span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="pln">input</span><span class="pun">(</span><span class="str">"director_id"</span><span class="pun">,</span><span class="pln"> array</span><span class="pun">(</span><span class="str">'label'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'Director'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'options'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> $directors</span><span class="pun">,</span><span class="pln"> </span><span class="str">'empty'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'-- All directors --'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'default'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">''</span><span class="pun">));</span><span class="pln">
		</span><span class="com">// Add a basic search </span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="pln">input</span><span class="pun">(</span><span class="str">"search"</span><span class="pun">,</span><span class="pln"> array</span><span class="pun">(</span><span class="str">'label'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">'Search'</span><span class="pun">,</span><span class="pln"> </span><span class="str">'placeholder'</span><span class="pln"> </span><span class="pun">=&gt;</span><span class="pln"> </span><span class="str">"Search..."</span><span class="pun">));</span><span class="pln">

		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="pln">submit</span><span class="pun">(</span><span class="str">"Valider"</span><span class="pun">);</span><span class="pln">

		</span><span class="com">// To reset all the filters we only need to redirect to the base_url</span><span class="pln">
		echo </span><span class="str">"&lt;div class='submit actions'&gt;"</span><span class="pun">;</span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Html</span><span class="pun">-&gt;</span><span class="pln">link</span><span class="pun">(</span><span class="str">"Reset"</span><span class="pun">,</span><span class="pln">$base_url</span><span class="pun">);</span><span class="pln">
		echo </span><span class="str">"&lt;/div&gt;"</span><span class="pun">;</span><span class="pln">
		echo $this</span><span class="pun">-&gt;</span><span class="typ">Form</span><span class="pun">-&gt;</span><span class="kwd">end</span><span class="pun">();</span><span class="pln">
		</span><span class="pun">?&gt;</span><span class="pln">
	</span><span class="tag">&lt;/div&gt;</span></pre>

<pre><code>
#############################################################
		<?php
		 // The base url is the url where we'll pass the filter parameters
		$base_urls = array('controller' => 'movies', 'action' => 'index');
		echo $this->Form->create("Filter",array('url' => $base_urls, 'class' => 'filter'));
		// add a select input for each filter. It's a good idea to add a empty value and set
		// the default option to that.
		echo $this->Form->input("genre_id", array('label' => 'Genre', 'options' => $genres, 'empty' => '-- All genres --', 'default' => ''));
		echo $this->Form->input("director_id", array('label' => 'Director', 'options' => $directors, 'empty' => '-- All directors --', 'default' => ''));
		// Add a basic search 
		echo $this->Form->input("search", array('label' => 'Search', 'placeholder' => "Search..."));

		echo $this->Form->submit("Valider");

		// To reset all the filters we only need to redirect to the base_url
		echo "<div class='submit actions'>";
		echo $this->Html->link("Reset",$base_url);
		echo "</div>";
		echo $this->Form->end();
		?>
#############################################################

</code></pre>

<h3>The Controller (MoviesController.php)</h3>

<pre><code>public function index() {
		$conditions = array();
		//Transform POST into GET
		if(($this->request->is('post') || $this->request->is('put')) && isset($this->data['Filter'])){
			$filter_url['controller'] = $this->request->params['controller'];
			$filter_url['action'] = $this->request->params['action'];
			// We need to overwrite the page every time we change the parameters
			$filter_url['page'] = 1;

			// for each filter we will add a GET parameter for the generated url
			foreach($this->data['Filter'] as $name => $value){
				if($value){
					// You might want to sanitize the $value here
					// or even do a urlencode to be sure
					$filter_url[$name] = urlencode($value);
				}
			}	
			// now that we have generated an url with GET parameters, 
			// we'll redirect to that page
			return $this->redirect($filter_url);
		} else {
			// Inspect all the named parameters to apply the filters
			foreach($this->params['named'] as $param_name => $value){
				// Don't apply the default named parameters used for pagination
				if(!in_array($param_name, array('page','sort','direction','limit'))){
					// You may use a switch here to make special filters
					// like "between dates", "greater than", etc
					if($param_name == "search"){
						$conditions['OR'] = array(
							array('Movie.title LIKE' => '%' . $value . '%'),
    						array('Movie.description LIKE' => '%' . $value . '%')
						);
					} else {
						$conditions['Movie.'.$param_name] = $value;
					}					
					$this->request->data['Filter'][$param_name] = $value;
				}
			}
		}
		$this->Movie->recursive = 0;
		$this->paginate = array(
			'limit' => 8,
			'conditions' => $conditions
		);
		$this->set('movies', $this->paginate());

		// get the possible values for the filters and 
		// pass them to the view
		$genres = $this->Movie->Genre->find('list');
		$directors = $this->Movie->Director->find('list');
		$this->set(compact('genres', 'directors'));

		// Pass the search parameter to highlight the text
		$this->set('search', isset($this->params['named']['search']) ? $this->params['named']['search'] : "");
	}

</code></pre>
