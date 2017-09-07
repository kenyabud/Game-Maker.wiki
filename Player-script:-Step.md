/// Player Script 
// You can write your code in this editor
// Move 

if(keyboard_check(ord("D")) ){

	x = x + 4;

	image_angle = 0;

	global.player_direction = image_angle;

}//end if Right 

if(keyboard_check(ord("A")) ){

	x = x - 4;

	image_angle = 180;

	global.player_direction = image_angle;

}//end if left


if(keyboard_check(ord("W")) ){

	y = y - 4;

	image_angle = 90;

	global.player_direction = image_angle;

}//end if Up


if(keyboard_check(ord("S")) ){

	y = y + 4;

	image_angle = 270;

	global.player_direction = image_angle;

}//end if 

//Shot

if (keyboard_check(vk_space)) {

	if(global.cooldown <= 0){

		instance_create_layer(x,y,layer, object_bullet);

		global.cooldown = 5; 

	 
	}
}
global.cooldown = global.cooldown -1; 

