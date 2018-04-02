# Lucha Component Hierarchy

## General
+ App
  + Header
  + Main (all other components are rendered inside here)
  + Footer \*

\* Footer is placed in different locations depending on the page view. On the main page it is located on the right sidebar, and on all other pages it is located at the bottom of the page.

# Splash Page
+ WelcomeForm

## Log In Form
+ LogInFormContainer
 + LogInForm

## Sign Up Form
+ SignUpFormContainer
 + SignUpForm

## Right Sidebar
+ SocialContainer
  + Social
+ Footer

## Left Sidebar
+ UserDetailsContainer
  + UserDetails
+ UserStatsContainer
  + UserStats

## My Activities
+ ActivitiesContainer
  + Activities
    + ActivityItemContainer
     + ActivityItem

## NavBar - Hover on user
+ UserMenu

## NavBar - Hover on "add"
+ AddMenu

## My Routes
+ MyRoutes
 + RoutesContainer
   + RoutesComponent
     + RouteItemContainer
       + RouteItem

## New Workout
+ ActivityFormContainer
  + ActivityForm
+ RouteFormContainer
  + RouteForm

## New Route
+ Map

## New Route Form
+ NewRouteFormContainer
  + NewRouteForm
