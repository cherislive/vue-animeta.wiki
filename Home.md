![Animate](https://github.com/cherislive/vue-animeta/blob/main/src/assets/Logo.png)

## Getting Started
The built-in transition system in VueJS is a breeze to use, but there is only so much you can do with CSS transitions. I wanted something more robust, but with same ease of use. Enter: Animeta.


This VueJS library marries the awesome power of <a href="//animejs.com" target="_blank">AnimeJS</a> with Vue's great built-in transition system, allowing developers to effortlessly implement impressive animations and transitions in their Vue-based apps.


***
Getting started is easy. First, install the package:
```
npm install vue-animeta --save
```
Then, include it in the component you want to use it in:
```
import animetaComponents from 'vue-animeta'

export default {
  components: {
    ...animetaComponents
  }
}
```

## Single Elements/Components

The usage of the animeta transition component is the same as the built-in <a href="//vuejs.org/v2/guide/transitions.html#Transitioning-Single-Elements-Components" target="_blank">VueJS transition</a>. The only difference is that instead of CSS, you pass a <strong>to</strong>, <strong>from</strong> and <strong>options</strong> object to the component to define the transition.


You can find a full list of properties you can use in the <a href="//animejs.com/documentation" target="_blank">AnimeJS documentation</a>.
```

              <div class="demo">
                <animeta-transition
                  :to="singleTo"
                  :from="singleFrom"
                  :options="singleOptions"
                >
                  <div class="demo-box" v-if="!singleHidden"></div>
                </animeta-transition>
              </div>
              <div class="demo-controls">
                <button class="button" @click="singleHidden = !singleHidden">
                  Click me
                </button>
              </div>
```


```
const to = {
  scale: 1,
  opacity: 1,
  translateX: 0,
  translateY: 0,
  borderRadius: 15
}

const from = {
  scale: 0,
  opacity: 0,
  translateX: 300,
  translateY: 300,
  borderRadius: 100
}

const options = {
  duration: 750
}

&lt;animeta-transition
  :to=&quot;{ ...to }&quot;
  :from=&quot;{ ...from }&quot;
  :options=&quot;{ ...options }&quot;
  @after-leave=&quot;doSomething()&quot;
  @after-enter=&quot;doSomething()&quot;
&gt;
  &lt;div v-if=&quot;!hidden&quot;&gt;&lt;/div&gt;
&lt;/animeta-transition&gt;
```

      <section class="section">
        <div class="section-inner">
          <h2 class="title is-small">Transition Lists</h2>
          <div class="columns">
            <div class="column">
              <p>
                As with single components, lists are also largely the same as
                their
                <a
                  href="//vuejs.org/v2/guide/transitions.html#List-Transitions"
                  target="_blank"
                  >Vue counterparts</a
                >. Transitions are defined the same way as single components.
              </p>
              <p>
                The one caveat is you <em>must</em> include the
                <strong>data-index</strong> property on the list items. This
                value should be the same as the index of the item in the array.
              </p>
              <div class="demo">
                <animeta-transition-group
                  tag="ul"
                  class="demo-list"
                  :to="{ scale: 1, opacity: 1 }"
                  :from="{ scale: 0, opacity: 0 }"
                  :options="{ duration: 500, delay: 50 }"
                >
                  <li
                    v-for="(item, i) in filteredList"
                    :key="i"
                    :data-index="i"
                  ></li>
                </animeta-transition-group>
              </div>
              <div class="demo-controls">
                <button class="button" @click="filterList = !filterList">
                  Click me
                </button>
              </div>
            </div>
            <div class="column">
              <pre class="code">
&lt;animeta-transition-group
  tag=&quot;ul&quot;
  :to=&quot;{ scale: 1, opacity: 1 }&quot;
  :from=&quot;{ scale: 0, opacity: 0 }&quot;
  :options=&quot;{ duration: 500, delay: 50 }&quot;
&gt;
  &lt;li
    v-for=&quot;(item, i) in computedList&quot;
    :key=&quot;i&quot;
    :data-index=&quot;i&quot;
  &gt;&lt;/li&gt;
&lt;/animeta-transition-group&gt;</pre
              >
            </div>
          </div>
        </div>
      </section>

      <div class="section">
        <hr class="rule" />
      </div>