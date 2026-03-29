# TOOD
Game Maker game
// ---------------------------------------------------------
// GLOBAL SPAWN CHECK
// ---------------------------------------------------------

if (!variable_global_exists("spawn_x")) {
    global.spawn_x = -1;
    global.spawn_y = -1;
}

// ---------------------------------------------------------
// STATE MACHINE
// ---------------------------------------------------------

enum PlayerState {
    GROUND,
    AIR,
    WALL,
    JUMP_INIT,
    FALLTHROUGH,
    UNCONSCIOUS
}

state = PlayerState.AIR;

// ---------------------------------------------------------
// MOVEMENT VARIABLES
// ---------------------------------------------------------

xsp     = 0;
ysp     = 0;

walk_speed   = 2;
run_speed    = 5;
crouch_speed = 1;
jump_speed   = 4;

air_speed = 2; 
grav         = 0.1;
on_ground    = false;

is_running   = false;
is_crouching = false;

jump_charge = 0;
jump_charge_max = 10; // tune this
jump_charge_rate = 5;

air_frames   = 0;
wall_memory = 0;

// fallthrough (downonly platforms)

down_hold_timer      = 0;
down_hold_required   = room_speed * 2; // 2 seconds at room_speed
on_downonly_platform = false;

// ---------------------------------------------------------
// PLAYER STATS
// ---------------------------------------------------------

hp                 = 500;
available_calories = 500;



// ---------------------------------------------------------
// ANIMATION DEFAULTS
// ---------------------------------------------------------

image_speed = 0.05;
image_index = 1;

// ---------------------------------------------------------
// SPAWN POSITION
// ---------------------------------------------------------

spawn_x = x;
spawn_y = y;

if (global.spawn_x != -1) {
    x = global.spawn_x;
    y = global.spawn_y;
}

// ---------------------------------------------------------
// DOOR COOLDOWN
// ---------------------------------------------------------

can_use_doors = false;
alarm[0]      = 90;

// ---------------------------------------------------------
// UNCONSCIOUS FLAG
// ---------------------------------------------------------

unconscious_triggered = false;

// input cache

key_down = false;
jump_charge = 0;
jump_charge_max = 10; // tune this
jump_charge_rate = 1; // tune this

// =========================
// PLAYER STEP EVENT
// =========================

// 1. UNCONSCIOUS CHECK
if (hp <= 0 && state != PlayerState.UNCONSCIOUS) {
    hp    = 0;
    state = PlayerState.UNCONSCIOUS;
}

// UNCONSCIOUS STATE
if (state == PlayerState.UNCONSCIOUS) {
    xsp        = 0;
    ysp        = 0;
    image_speed = 10;

    if (!unconscious_triggered) {
        unconscious_triggered = true;
        alarm[1] = game_get_speed(gamespeed_fps) * 1;
    }
    exit;
}

// --------------------------------
// ROOM BOUNDS
// --------------------------------
x = clamp(x, 0, room_width);
y = clamp(y, 0, room_height);

// --------------------------------
// INPUT
// --------------------------------
key_down     = keyboard_check(vk_down);
var input    = keyboard_check(vk_right) - keyboard_check(vk_left);
var jump_pressed = keyboard_check_pressed(vk_space);

// --------------------------------
// CROUCH / RUN STATES
// --------------------------------
var ceiling_block = place_meeting(x, y - 8, obj_parent_solid);

if (key_down && on_ground && state != PlayerState.JUMP_INIT) is_crouching = true;
if (!key_down && !ceiling_block)                             is_crouching = false;

is_running = (keyboard_check(vk_up) && input != 0 && !is_crouching && state != PlayerState.JUMP_INIT);

if (is_crouching)      move_speed = crouch_speed;
else if (is_running)   move_speed = run_speed;
else                   move_speed = walk_speed;

// air horizontal speed override
if (state == PlayerState.AIR) {
    move_speed = air_speed;
}

// --------------------------------
// DOWNONLY PLATFORM CHECK
// --------------------------------
on_downonly_platform = place_meeting(x, y + 1, obj_parent_downonly_solid);

if (on_downonly_platform && key_down && state == PlayerState.GROUND) {
    down_hold_timer += 1;
    if (down_hold_timer >= down_hold_required) {
        state           = PlayerState.FALLTHROUGH;
        on_ground       = false;
        down_hold_timer = 0;
        y += 1;
    }
} else {
    down_hold_timer = 0;
}

// --------------------------------
// HORIZONTAL MOVEMENT
// --------------------------------
if (state != PlayerState.JUMP_INIT) {
    if (input != 0) {
        xsp = input * move_speed;
    } else {
        xsp = lerp(xsp, 0, 0.25);
        if (abs(xsp) < 0.1) xsp = 0;
    }
}

// --------------------------------
// JUMP INIT STATE
// --------------------------------
if (state == PlayerState.JUMP_INIT) {

    ysp = 0;

    if (on_ground)
        xsp = 0;

    jump_charge = clamp(jump_charge + jump_charge_rate, 0, jump_charge_max);

    sprite_index = spr_player_jump;
    image_speed  = 0;
    image_index  = 1;

    if (!keyboard_check(vk_space)) {
        var jump_force = jump_speed * (jump_charge / jump_charge_max);

        // simple charged jump (wall jump handled in WALL state)
        ysp = -jump_force;

        jump_charge = 0;
        state       = PlayerState.AIR;
        on_ground   = false;
        air_frames  = 3;
    }

    exit;
}

// --------------------------------
// GRAVITY (except WALL)
// --------------------------------
if (state != PlayerState.WALL) {
    ysp += grav;
}

ysp = clamp(ysp, -10, 10);

// --------------------------------
// APPLY PHYSICS
// --------------------------------
var collision_result;

// X axis (with slopes)
collision_result = collision_x(id, xsp);
x = collision_result[0];
if (collision_result[1]) xsp = 0;
y = collision_result[2];

// Y axis
collision_result = collision_y(id, round(ysp));
y = collision_result[0];
if (collision_result[1]) ysp = 0;
//cieling check
if (place_meeting(x, y - 1, obj_parent_solid)) {
            while (place_meeting(x, y - 1, obj_parent_solid)) {
                y += 1;
            }
        }
		
		// SAFETY CLAMP (this is the correct place)
x = clamp(x, 0, room_width);
y = clamp(y, 0, room_height);
// --------------------------------
// ENVIRONMENT FLAGS
// --------------------------------
on_ground =
    place_meeting(x, y + 1, obj_parent_solid) ||
    place_meeting(x, y + 1, obj_parent_downonly_solid);

// walls: climbables + cliffs
var wall_left  =
    place_meeting(x - 2, y, obj_parent_climbable) ||
    place_meeting(x - 2, y, obj_cliff);

var wall_right =
    place_meeting(x + 2, y, obj_parent_climbable) ||
    place_meeting(x + 2, y, obj_cliff);

var on_wall = (wall_left || wall_right) &&
              !on_ground &&
              (state != PlayerState.JUMP_INIT) &&
              (wall_memory == 0);

// wall memory (regrab inhibit)
if (!on_wall && state == PlayerState.WALL) {
    wall_memory = 20;
} else if (wall_memory > 0) {
    wall_memory -= 1;
}

// --------------------------------
// STATE MACHINE
// --------------------------------
switch (state) {

    case PlayerState.GROUND:

        if (!on_ground) {
            state = PlayerState.AIR;
        }
        else if (on_wall && wall_memory == 0) {
            state = PlayerState.WALL;
        }
        else if (jump_pressed && !on_wall) {
            state      = PlayerState.JUMP_INIT;
            jump_init  = true;
            jump_timer = 0;

            sprite_index = spr_player_jump;
            image_speed  = 1;
            image_index  = 2;
        }

    break;


    case PlayerState.AIR:

        if (on_ground) {
            state = PlayerState.GROUND;
        }
        else if (on_wall && wall_memory == 0) {
            state = PlayerState.WALL;
        }

    break;


    case PlayerState.WALL:

        // stick to wall (no gravity)
        ysp = 0;

        // climb up/down
        var climb_y = 0;
        if (keyboard_check(vk_up))   climb_y = -1;
        if (keyboard_check(vk_down)) climb_y =  1;

        // PREVENT climbing upward into ceilings
        if (climb_y < 0 && place_meeting(x, y - 1, obj_parent_solid)) {
            climb_y = 0;
        }

        // APPLY CLIMB MOVEMENT
        if (climb_y != 0) {
            var res = collision_y(id, climb_y);
            y = res[0];
        }

        // CORRECT head overlap if it still happens
        if (place_meeting(x, y - 1, obj_parent_solid)) {
            while (place_meeting(x, y - 1, obj_parent_solid)) {
                y += 1;
            }
        }

        // WALL JUMP
        if (jump_pressed) {

            // push away from wall
            if (wall_left)  x += 4;
            if (wall_right) x -= 4;

            // small vertical nudge
            y -= 1;

            ysp = -jump_speed;
            xsp = (wall_left ? jump_speed : -jump_speed);

            state = PlayerState.AIR;
        }
        else if (!on_wall || on_ground) {
            state = on_ground ? PlayerState.GROUND : PlayerState.AIR;
        }

    break;


    case PlayerState.FALLTHROUGH:

        var inside_downonly =
            place_meeting(x, y, obj_parent_downonly_solid) ||
            place_meeting(x, y - 1, obj_parent_downonly_solid);

        if (!key_down && !inside_downonly) {
            if (on_ground) state = PlayerState.GROUND;
            else           state = PlayerState.AIR;
        }

    break;
} // ← this closes switch(state)

// --------------------------------
// SPRITE FLIP
// --------------------------------
if (!jump_pressed) {
    if (xsp != 0) image_xscale = sign(xsp);
}

// --------------------------------
// COIN PICKUP
// --------------------------------
var c = instance_place(x, y, obj_coin);
if (c != noone) {
    with (c) instance_destroy();
    available_calories += 100;
}

// --------------------------------
// ANIMATION
// --------------------------------
if (state == PlayerState.WALL) {

    sprite_index = spr_player_wallhang;
    image_speed  = 0;

} else if (state == PlayerState.JUMP_INIT || !on_ground) {

    sprite_index = spr_player_jump;
    image_speed  = 0;

    var g    = instance_nearest(x, y, obj_parent_solid);
    var dist = (g != noone) ? point_distance(x, y, g.x, g.y) : 9999;

    image_index = (dist > 30) ? 4 : 3;

} else {

    if (is_crouching && xsp == 0) {
        sprite_index = spr_player_crouch;
        image_index  = 0;
        image_speed  = 0;
    }
    else if (is_crouching) {
        sprite_index = spr_player_crouch;
        image_speed  = 1;
    }
    else if (xsp == 0) {
        sprite_index = spr_player_idle;
        image_speed  = 1;
    }
    else if (is_running) {
        sprite_index = spr_player_run;
        image_speed  = 1;
    }
    else {
        sprite_index = spr_player_walk;
        image_speed  = 1;
    }
}

// --------------------------------
// CALORIE DRAIN
// --------------------------------
available_calories -= 0.1;
if (available_calories < 0) available_calories = 0;

if (available_calories <= 0) hp -= 1;

if (distance_to_object(obj_adept) <= 20 && keyboard_check_pressed(vk_alt)) {
    scrpt_feeding(self, obj_adept);
}

// --------------------------------
// DOOR COLLISION
// --------------------------------
if (place_meeting(x, y, obj_door_rock_bush)) {
    with (instance_place(x, y, obj_door_rock_bush)) {
        event_perform(ev_collision, obj_player);
    }
}


/// ADEPT CREATE EVENT 


//                          CORE STATS

hp = 1000;
available_calories = 100;
stored_calories = 0;


//                          TIMERS

timer = 1000;          // main countdown
damage_timer = 30;     // secondary damage timer


//                          STATE MACHINE

enum AdeptState {
    NORMAL,
    UNCONSCIOUS
}

state = AdeptState.NORMAL;

//            Prevents alarm from being set repeatedly
unconscious_triggered = false;

// ADEPT STEP EVENT 


//            1. ENTER UNCONSCIOUS STATE IF HP <= 0

if (hp <= 0 && state != AdeptState.UNCONSCIOUS) {
    hp = 0; // clamp so it never goes negative
    state = AdeptState.UNCONSCIOUS;
}


//                           2. STATE MACHINE

switch (state) {

   
    //                  NORMAL ADEPT BEHAVIOR 
  
    case AdeptState.NORMAL:

        // MAIN TIMER
        if (timer > 0) {
            timer -= 1;
        }

        // TIMER EXPIRED → apply damage once, then reset
        if (timer <= 0) {
            hp -= 1;
            scrpt_reset_damage_cycle();
        }

        // DAMAGE TIMER (only deals damage while main timer is running)
        if (timer > 0) {
            damage_timer -= 0.120;

            if (damage_timer <= 0) {
                hp -= 1;
                damage_timer = 30;
            }
        }

        // CALORIE DRAIN
        available_calories -= 0.1;
        if (available_calories < 0) available_calories = 0;

        if (available_calories <= 0) {
            hp -= 1;
        }

    break;


    
    //               UNCONSCIOUS / DEATH 
    
    case AdeptState.UNCONSCIOUS:

        // Freeze all behavior
        timer = 0;
        damage_timer = 0;
show_debug_message(state)
        // Trigger restart ONCE
        if (!unconscious_triggered) {
            unconscious_triggered = true;
           alarm[0]=game_get_speed(gamespeed_fps) *1;
        }
show_debug_message(state)
    break;
}

//----------ADEPT ALARM 0 EVENT---------//
room_restart();
show_debug_message(state)
//ADEPT DRAW GUI
draw_text(10,25,"hexapod hp: "+string(hp))
draw_text(10,40,"timer: "+string(timer))
draw_text(10,55,"damage timer: "+string(damage_timer))
draw_text(10,85,"hexapod ac: "+string(available_calories))

//DOOR CREATE
// How close the player must be to trigger the door
use_radius = 32; // adjust to taste

// Where the player should appear in room_2
target_room = room_2;
target_x = 375;
target_y = 125;

//DOOR STEP
// Only allow door if no coins exist
if (instance_exists(obj_coin)) {
    exit; // coins still exist, door stays locked
}

// Check distance to player
var p = obj_player;

if (instance_exists(p)) {
    var dist = point_distance(x, y, p.x, p.y);

    if (dist < use_radius && p.can_use_doors) {
        // Set spawn point for next room
        global.spawn_x = target_x;
        global.spawn_y = target_y;

        room_goto(target_room);
    }
}

//DOOR 2 CREATE
// How close the player must be to trigger the door
use_radius = 32; // adjust to taste

// Where the player should appear in room_2

target_room = room_3;
target_x = 347;
target_y = 656;

//DOOR STEP
// Only allow door if no coins exist
if (instance_exists(obj_coin)) {
    exit; // coins still exist, door stays locked
}

// Check distance to player
var p = obj_player;

if (instance_exists(p)) {
    var dist = point_distance(x, y, p.x, p.y);

    if (dist < use_radius && p.can_use_doors) {
        // Set spawn point for next room
        global.spawn_x = target_x;
        global.spawn_y = target_y;

        room_goto(target_room);
  show_debug_message("room_goto")  }
}

//ROCK BUSH DOOR
// How close the player must be to trigger the door
use_radius = 32; // adjust to taste

// Where the player should appear in room_2
target_room = room_2;
target_x = 618;
target_y = 282;

//ROOCK BUSH STEP
// Only allow door if no coins exist
if (instance_exists(obj_coin)) {
    exit; // coins still exist, door stays locked
}

// Check distance to player
var p = obj_player;

if (instance_exists(p)) {
    var dist = point_distance(x, y, p.x, p.y);

    if (dist < use_radius && p.can_use_doors) {
        // Set spawn point for next room
        global.spawn_x = target_x;
        global.spawn_y = target_y;

        room_goto(target_room);
    }
}

			//COIN CREATE
with (obj_adept) {
	timer = 1000; 
	damage_timer = 30;
	}

            //COIN DESTROY
// Reset adept timers
with (obj_adept) {
    timer = 1000;
    damage_timer = 30;
}

// Check if this was the last coin
if (!instance_exists(obj_coin)) {
    with (obj_door_1) {
        can_enter = true; // unlock the door
    }
}

//CONTROLLER CREATE
global.spawn_x = -1;
global.spawn_y = -1;

                   // COLLISION SCRIPT X
function collision_x(object, xsp)
{
    var px = object.x;
    var py = object.y;

    var nextx = px + xsp;
    var hit = false;

    // --- HORIZONTAL COLLISION (WALLS / CLIMBABLES) ---
    // Only obj_climbable should block horizontal movement
    if (place_meeting(nextx, py, obj_climbable))
    {
        var signx = sign(xsp);
        while (!place_meeting(px + signx, py, obj_climbable))
        {
            px += signx;
        }
        hit = true;
        xsp = 0;
    }
    
	else if (place_meeting(nextx, py, obj_cliff))
    {
        var signx = sign(xsp);
        while (!place_meeting(px + signx, py, obj_cliff))
        {
            px += signx;
        }
        hit = true;
        xsp = 0;
    }
	
	else
    {
        px = nextx;
    }

    // --- SLOPE UP ADJUSTMENT (GROUND ONLY) ---
    // Only obj_solid should be used for slopes
    if (!hit && xsp != 0)
    {
        for (var u = 0; u <= 5; u++)
        {
            if (!place_meeting(px, py - u, obj_solid) &&
                !place_meeting(px + sign(xsp), py - u, obj_solid))
            {
                py -= u;
                break;
            }
        }
    }

    // --- SLOPE DOWN ADJUSTMENT (GROUND ONLY) ---
    if (!hit)
    {
        for (var d = 0; d <= 3; d++)
        {
            if (place_meeting(px, py + d + 1, obj_solid))
            {
                py += d;
                break;
            }
        }
    }

    return [px, hit, py];
}

//COLLISION Y SCRIPT0.0
function collision_y(object, ysp)
{
    var px = object.x;
    var py = object.y;

    var nexty = py + ysp;
    var hit = false;

    // --- VERTICAL COLLISION ---
    if (place_meeting(px, nexty, obj_solid))
    {
        var signy = sign(ysp);

        // Move pixel by pixel until blocked
        while (!place_meeting(px, py + signy, obj_solid))
        {
            py += signy;
        }

        hit = true;
        ysp = 0;
    }
    else
    {
        py = nexty;
    }

    return [py, hit];
}

//FEEDING SCRIPT

function scrpt_feeding(player, adept)
{
    if (player.available_calories >= 100)
    {
        player.available_calories -= 100;
        adept.available_calories += 100;
    }
}

