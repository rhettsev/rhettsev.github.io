{
  "parentLabel": "All projects",
  "eyebrow": "ILLINOIS BAJA · DRIVETRAIN ENGINEERING",
  "title": "2/4WD Dog Clutch",
  "weight": 1,
  "description": "Dog clutch redesign for Illinois Baja, with improved engagement reliability and reduced mass.",
  "deck": "Redesign of the Illinois Baja 2/4WD engagement mechanism",
  "hero": "images/details/shifter-1.png",
  "heroAlt": "Redesigned dog clutch assembly with actuation fork and linear actuator",
  "heroClass": "cad-cover",
  "meta": [
    {
      "label": "TEAM",
      "value": "5 members"
    },
    {
      "label": "WHEN",
      "value": "Fall 2025"
    },
    {
      "label": "FOCUS",
      "value": "CAD · FEA · Topology optimization"
    }
  ],
  "overview": "Throughout Fall Semester 2025, I worked on a 5-person team to refine and finalize the dog clutch CAD model to improve 4WD-to-2WD engagement reliability. We focused on dog tooth count and geometry, friction and load paths in the actuation fork, and wear between the actuator and shaft. The result was more reliable engagement and a more compact packaging design.",
  "metrics": [
    {
      "value": "45%",
      "label": "Reduction in weight"
    },
    {
      "value": "39%",
      "label": "Reduction in volume"
    },
    {
      "value": "1.5×",
      "label": "Maximum expected load withstood"
    }
  ],
  "blocks": [
    {
      "title": "Dog teeth redesign",
      "paragraphs": [
        "After finalizing our improvements to the actuation system, we focused on dog tooth count and geometry. Research and topology optimization led us to a curved four-tooth configuration, balancing stress reduction with reliable engagement.",
        "Curved teeth allow for smooth engagement regardless of driveshaft speed differentials. We optimized the profiles with a 30° backlash angle to minimize lost motion and support precise, repeatable engagement under high-load conditions."
      ],
      "images": [
        {
          "src": "images/details/shifter-2.png",
          "alt": "Driven dog tooth geometry",
          "caption": "Driven dog tooth geometry"
        },
        {
          "src": "images/details/shifter-3.png",
          "alt": "Driving dog tooth geometry",
          "caption": "Driving dog tooth geometry"
        },
        {
          "src": "images/details/shifter-4.png",
          "alt": "Finite element analysis and loading scenarios for the dog clutch",
          "caption": "Finite element analysis and loading scenarios for the dog clutch"
        }
      ],
      "eyebrow": "ENGINEERING PROCESS"
    },
    {
      "title": "Actuation fork redesign",
      "paragraphs": [
        "Our original setup relied on a single shear pin pulling one side of the teeth out of engagement to convert the drivetrain into 2WD. Finite element analysis and multibody dynamics simulations showed excessive stress under realistic resistance.",
        "We redesigned the actuator fork with support ears on both sides of the bushing. This improved load distribution and reduced stress by approximately 50% relative to the original design. The spring mechanism forces the actuator into 4WD in the case of failure."
      ],
      "images": [
        {
          "src": "images/details/shifter-0.png",
          "alt": "Original actuator fork CAD",
          "caption": "Original actuator fork CAD"
        },
        {
          "src": "images/details/shifter-5.png",
          "alt": "Redesigned actuator fork assembly",
          "caption": "Redesigned actuator fork assembly"
        },
        {
          "src": "images/details/shifter-6.png",
          "alt": "Actuator support and bushing detail",
          "caption": "Actuator support and bushing detail"
        },
        {
          "src": "images/details/shifter-7.png",
          "alt": "Dog clutch assembly and actuation system",
          "caption": "Dog clutch assembly and actuation system"
        }
      ],
      "eyebrow": "ENGINEERING PROCESS"
    },
    {
      "title": "Wear reduction",
      "paragraphs": [
        "Our final focus was minimizing wear at the contact regions between the actuation fork and the dog clutch shaft, a common shortcoming identified in our research.",
        "We proposed a thin brass or nylon sheet at the contact points to reduce wear without affecting engagement performance. This concept has not yet been tested and is planned for evaluation in the following semester."
      ],
      "images": [],
      "eyebrow": "NEXT STEPS"
    }
  ],
  "next": {
    "label": "NEXT PROJECT",
    "title": "Differential R&D",
    "url": "/projects/differential-rd-in-progress/",
    "button": "View differential research"
  }
}
