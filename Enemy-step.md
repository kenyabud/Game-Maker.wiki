/// Enemy steps 
// Enemy Movement 

if(instance_exists(player_object) ){
  move_towards_point(player_object.x, player_object.y, spd);
}//if player exist

image_angle = direction;

if( hp <= 0 ){
  instance_destroy();
}// enemy if statement 

