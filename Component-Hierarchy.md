# Lucha Component Hierarchy

## General
+ App
  + Header
  + Main (all other components are rendered inside here)
  + Footer \*

\* Footer is placed in different locations depending on the page view. On the main page it is located on the right sidebar, and on all other pages it is located at the bottom of the page.  

![Main Page](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/04%20-%20Main%20Page.png)

## Splash Page
+ WelcomeForm  

![Splash Page](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/01%20-%20Splash%20Page.png)

## Log In Form
+ LogInFormContainer
  + LogInForm  

![Log In Form](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/02%20-%20Log%20In%20Form.png)

## Sign Up Form
+ SignUpFormContainer
  + SignUpForm  

![Sign Up Form](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/03%20-%20Sign%20Up%20Form.png)

## Right Sidebar
+ SocialContainer
  + Social
+ Footer  

![Main Page - Right sidebar detail](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/05%20-%20Main%20Page%20-%20Right%20sidebar%20detail.png)

## Left Sidebar
+ UserDetailsContainer
  + UserDetails
+ UserStatsContainer
  + UserStats  

![Main Page - Left sidebar detail](https://github.com/azuzunaga/lucha/blob/master/app/assets/images/wireframes/06%20-%20Main%20Page%20-%20Left%20sidebar%20detail.png)

## My Activities
+ ActivitiesContainer
  + Activities
    + ActivityItemContainer
     + ActivityItem  

![Main Page - My activities](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/07%20-%20Main%20Page%20-%20My%20Activities.png)

## NavBar - Hover on user
+ UserMenu  

![Main Page - Hover on user detail](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/08%20-%20Main%20Page%20-%20Hover%20on%20user%20detail.png)

## NavBar - Hover on "add"
+ AddMenu  

![Main Page - hover on add detail](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/09%20-%20Main%20Page%20-%20Hover%20on%20%22add%22%20detail.png)

## My Routes
+ MyRoutes
 + RoutesContainer
   + RoutesComponent
     + RouteItemContainer
       + RouteItem  

![My Routes Page](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/10%20-%20My%20Routes%20Page.png)

## New Workout
+ ActivityFormContainer
  + ActivityForm
+ RouteFormContainer
  + RouteForm  

![New Workout Form](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/11%20-%20New%20Workout.png)

## New Route
+ Map  

![New Route Page](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/12%20-%20New%20Route%20-%20Creation.png)

## New Route Form
+ NewRouteFormContainer
  + NewRouteForm  
  
![New Route Form](https://raw.githubusercontent.com/azuzunaga/lucha/master/app/assets/images/wireframes/13%20-%20New%20Route%20-%20Creation%20Save.png)
