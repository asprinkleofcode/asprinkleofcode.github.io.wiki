# November 23, 2025

## Summary
Today, I developed the about me page fully.  I wanted to keep the "cute space" theme going so I played around with creating stars. I have a decent StarsComponent created that could use some more genericizing. There could be a future project where I make it a true library. I had some issues deploying the website since I forgot about the need for Hash routing. See lessons learned for more details.  

## Outcomes
* About Me primary page is deployed and matches the wireframe
* Had a refresher on SPA and hash routing
* Created a cute Star component for the background

## Lessons Learned
Anything following the '#' in websites configured to use HashRouting is rendered purley client-side. This is important for simple servers like github pages since no specific server side configuration will exist to map different paths to true routes. In hash routing, all routes will effectively map to the same index.html. It's the Javascript that will dynamimcally update the pages content.


# November 22, 2025

## Summary
I wanted to take a day and establish a solid, software development process. I'm coming from a background in Azure Devops so exploring all the different functionalities in Github Projects has been fun. I created a couple of milestones and user stories. 

## Outcomes
* Milestone for landing page were closed.
* Milestone for About Me page were created.
* First User Stories were created. 
* Wiki format was created to document the overall process and progress of the project.
* Wireframes for the About Me page were created.


# November 21, 2025

## Summary
With the header and footer established, next was creating a Landing Page. I thought it would be cute to perpetuate the stars on hover to the base landing page. 

## Outcomes
* Researched React project structures for when "Pages" are added. It seems that components that are used across pages goes in the components folder and pages go inside of a folder inside a pages folder. 
* I also realized the colors were not matching up exactly between pages. I learned how you can centralize the colors into a single .css file, register it, and reference the colors in --var format everywhere. I'm not sold on it but it at least ensures consistency.
* The Landing Page being complete marked a milestone completion. PR was raised and merged.

# November 20, 2025

## Summary
I added a Footer component using the Footer component from Flowbite. I added just the simple one, along with the social media channels.  I styled it using similar colors.

## Outcomes
* Footer component was added

## Lessons Learned
* Since the component in Flowbite was called "Footer" and I named my component "Footer", an infinite rendering occurred since React could not determine which Footer was referenced. Rather than rename my "Footer" component, I imported the Flowbite Footer under a different name.

# November 19, 2025

## Summary
When starting a web project, I typically begin with components that will appear on all of the pages. The Header and Footer are natural places to start. I decided to start with the Header, since it is more complicated due to routing. I also think it is a great time to establish a starting "theme" for a website.  I wanted something sleek, professional, and feminine. 

## Outcomes
* Header component was created and it utilizes the Flowbite Navbar
* asprinkleofcode.js Theme was creating using the Flowbite standards.
* Theme was added to the ThemeProvider in the App.jsx file 
* Deployed from a branch tagged with qa for testing
* I added some cute touches, like on hover of Alisha Korba a star appears 

# October 12, 2025

## Summary
This project took a backseat to Work and my personal life. I did do some research into the direction the company I work for is taking new web development work. They are using a component library called Flowbite. 

## Outcomes
* I followed this tutorial to add Flowbite to the project: https://flowbite-react.com/docs/guides/vite
* I also deployed the preconfigured page with a sample button from Flowbite to confirm the webpage was configured correctly.

# July 28, 2025

## Summary

Now that an "out-of-the-box" project has been initialized, I want to deploy it to the free hosting github uses out of the box.  I learned about actions, and wrote a yml file to be checked into the repository. The website is now live!

## Outcomes
* main.yml was checked into the repository and linked to a Github action
* The main branch was deployed using the action 

## Lessons Learned
* I have wrote many yml pipelines for Azure Devops. While the syntax is mostly the same, I now know I need to pay extra attention to nuances such as directory pathing. 

# July 27, 2025

## Summary

I decided to begin learning React to get ahead of the curve. The company I work for has started developing primary in React for future work instead of Angular, which I am very familiar with. I also wanted to seize the opportunity to use this as a project outside of work to demonstrate my mastery of the software development process.

## Outcomes
* Repository is created and my local machine was configured
* I followed this tutorial to configure React+Vite: https://react.dev/learn/build-a-react-app-from-scratch#vite 
* This is the method that others within my company follow when initializing a project