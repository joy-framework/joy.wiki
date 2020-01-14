Normally in web frameworks you have separate files for your templates/views and your real code (nodejs, python, ruby, whatever).

In joy, you don’t have that, you have the code and the html (sort of) in the same file right next to each other! It could be madness, or it could be great, depends on how you’re feeling that day. I’m feeling good about it, so let’s see how it looks:

```clojure
(import joy :prefix "")

(defn app [response]
  (let [{:body body} response]
    (respond :html
      (html
       (doctype :html5)
       [:html {:lang "en"}
        [:head
         [:meta {:charset "utf-8"}]
         [:meta {:name "viewport" :content "width=device-width, initial-scale=1"}]
         [:link {:href "/app.css" :rel "stylesheet"}]
         [:title "joy!"]]
        [:body
         body
         [:script {:src "/app.js"}]]]))))
```

Aside from the excessive parenthesis at the end, it looks similar to something like react where the code is separate from the markup. So not exactly revolutionary anymore, which is great because joy aims to be a boring framework for exciting, lispy people!

Here’s another example of where having the html just be the code shines

```clojure
(defn list-item [item]
  (let [{:name name} item]
    [:li name]))


(defn index [request]
  (let [{:db db} request
        items (fetch-all db [:items])]
    [:ul
     (map list-item items)]))
```

Look! You're just using the language to do loop stuff, no templates! No slim, haml, erb, jinja, ejs or anything of that extra stuff, just use janet!

And another final example of how everything gets escaped by default and you have to explicitly call `raw` to get an html string in there:

```clojure
(import joy :prefix "")
(import moondown)

(defn show [request]
  (let [title (get-in request [:params :title])]
    (with-file [f (string "posts/" title ".md")]
      (render :html
        [:div {:class "white bg-transparent lh-copy mt4"}
          (raw (moondown/render (string (file/read f :all))))]))))
```

I hope this clears up any confusion about those square brackets and colons if you’ve never seen this kind of syntax before