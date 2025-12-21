# Operating Platforms

This repository contains a software design document created for a fictional client, The Gaming Room. In our scenario, 
The Gaming Room has an Android game called "Draw It or Lose It", similar to the 1980s game show "Win, Lose, or Draw",
where teams compete to guess what is being drawn. The application renders images from a library of stock art as clues.
The goal for was to provide a design for "Draw It or Lose It" to be deployed as a web application.

Developing the document was a rewarding process. I'm particularly pleased with the discussion of the domain model,
which describes the object-oriented structure of the application. We didn't really "develop" any code for this class,
per se, but merely supplied the implementations for provided interfaces. So, in that sense, the clear names and
signatures of the interface methods were helpful in creating the proper implementations. While the class did touch
on security considerations, there wasn't room in the design document for a thorough exploration of this. I'm looking
forward to the dedicated class on this subject which I expect will go into more detail.

It was important to interpret the user's needs in terms of memory and disk footprint as well as the potential latency
inherent in downloading a pile of images while waiting for a game to start, or (worse) in the middle of a timed game.
The needs of the users are paramount in designing any application because, if not to serve the needs of the users,
what is the application for? We don't usually intend to write our applications for our own amusement and then lock
them away where no one can see or benefit from them.

We used UML diagrams as well as plain-English discussion as design tools. In my experience, if the target audience is
software developers, then writing documents of this kind is often time ill-spent. Consider that software developers
work with code every day of their working lives. It's a language in which they are fluent, in which there is no
ambiguity or room for interpretation, and which is so exact and precise that it can be executed by a computer.
Documents that live outside the code are often not maintained when the code changes, and the code is the final source
of truth about what the application actually does. It's best to take the time spent building UML documents and other
documentation artifacts and instead use it to ensure that the code is clean, readable, well-refactored, and easy for
software developers to understand.

If the audience for documentation is non-technical (marketing, finance, or other business-end folk) then they really
won't need--or be likely to understand--a document at the detail level of a UML diagram. Outside the development team,
no one needs to know which classes have a one-to-many relationship or what methods are inherited from which parent
class. Instead, the business group should be concerned with user stories, requirements, and high-level descriptions
of what the application does and what its user-facing behavior is.
