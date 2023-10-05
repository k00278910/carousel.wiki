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

5. Edit App.jsx
* Take in the data prop (data property).  <Carousel data={slides} />

6. Map through data items Carousel.jsx
* export const Carousel = ({ data }) => {
  // eslint-disable-next-line react/prop-types
  return (
    <div>
      {data.map((item, idx) => {
        // eslint-disable-next-line react/jsx-key
        return <img src={item.src} alt={item.alt} key={idx} />
      })}
    </div>
  )
7. Images are rendered, must add some styling to div in App.jsx that contains data.map & each image
* <div className='carousel'> & <img src={item.src} alt={item.alt} key={idx} className='slide'/>
* Edit carousel.css

8. Import arrows & indicators to carousel.jsx
* <BsArrowLeftCircleFill /> & <BsArrowLeftCircleFill />
* Add indicators using <span>

9. Must style arrow & indicator elements in Carousel.jsx to become visible
* Add classNames arrows, indicators
* Now add styling for elements in Carousel.css

10. Must now add functionality to the arrow & indicator components to enforce movement of slides
* Import the use state hook in Carousel.jsx* import React,{useState} from "react"
* Set the variable and state for slides * const [slide,setSlide] 
* Add conditional classname to only show slide at current index. className={slide === idx ? 'slide' : 'slide slide-hidden'}

11. Must add style for slide-hidden

12. Want indicators to show which slide we are currently on
* Add functionality to Carousel.jsx
* Add conditional className to check if slide is at current index on indicators.
className={
                slide === idx ? 'indicator' : 'indicator indicator-inactive'
              }
13. Add styling to class indicator-inactive.
14. Control the slide that we are on, using indicators & arrows. Add two functions to Carousel.jsx inside export const Carousel 
* nextSlide(), Take current slide value and add one to it, then call set slide function using that variable
* prevSlide(), Take current slide value and remove one from it, then call set slide function using that variable

15. We want the nextSlide & prevSlide functions to be called when we click on the arrows.
* <BsArrowLeftCircleFill className="arrow arrow-left" onClick={prevSlide} />
* <BsArrowRightCircleFill className="arrow arrow-right" onClick={nextSlide}/>

16. Must limit the amount of slides on display to amount of image elements. 
* Add a conditional element for nextSlide & prevSlide functions.
* If slide image is equal to max, wrap it around to first image & if slide image is equal to zero, wrap it around to final image

 if slide image is equal to max, wrap it around to first image
    setSlide(slide === data.length - 1 ? 0 : slide + 1)
 if slide image is equal to zero, wrap it around to final image
    setSlide(slide === 0 ? data.length - 1 : slide - 1)

17. Add functionality to indicators, current page when pressed
* Add function to "indicators" onClick 
It must set slide to index of button that has been clicked
onClick={() => setSlide(idx)}

18. Center carousel on page.
* Add to App.css

