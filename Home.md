Welcome to the carousel wiki!
Pre. Cleanup & CSS

1. Create the Data (create data folder in src):
* Create file carouselData.json. Consists of object & field of carousel data called slides, which consists of an array of slide objects.
* Use lorem picsum (provides URL's for images), specify a "seed" that you intend to provide, paste the static image url into "src" in slide object.
* Repeat within the array as necessary.

2. Work on the Component (create components folder in src): 
* Create a components file called Carousel.jsx
* In same folder create Carousel.css
* In the jsx file type rafc (creates the boilerplate for the functional component), (install extension "ES7 React/Redux/GraphQL/React-Native snippets")
* Add import './Carousel.css'
* Update to export const Carousel = () => { return ( <div> <div>Carousel</div> </div> ) }

3. Edit App.jsx
* import { Carousel } from './components/carousel'
* Must import slides data from carouselData.json file. import { slides } from './data/carouselData.json'

* Display on function App()
function App() {
  return (
    <div className="App">
      <Carousel data={slides} />
    </div>
  )
}

