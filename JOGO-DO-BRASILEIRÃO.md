/** Crashy Carz!
 * 
 * Survive as long as you can without crashing into the other cars!
 * 
 * THIS IS A PROMOTIONAL PROGRAM, VISIT THE REAL GAME HERE!!
 * https://www.khanacademy.org/cs/crashy-carz/4766290836930560
 * 
 * I'll be finishing up more WIPs/updating old games in the near future so subbing is defo worth it =D
 * https://www.khanacademy.org/cs/-/5778863486599168
 * 
 * 
 * UPDATES LIST
 * - Added WASD controls
 * - Complete revamp to the menu
 * - Updated color scheme
 * - New cars
 * - Explosion particles when cars collide
 * - Clock power up gives extra points
**/

{
smooth();//Smoothing it out
textFont(createFont("Trebuchet MS Bold"));//Neat font, huh?
var rColor = random(255);//Random menu car color

//To replace the `new` function
/**@created_by MKaelin368 (KWC) (c) 2017**/
var construct = (0, function () {
    var result = Object.create(this.prototype);
    this.apply(result, arguments);
    return result;
});

var carGraphics = [
    [
        function(x,y,r,c) {
            pushMatrix();
            translate(x,y);
            rotate(r+90);
            noStroke();
            fill(10,24,40);
            rect(-15,-15,30,2);//axle
            fill(54,73,88);
            rect(-20,-20,10,12,2);//wheel
            rect(10,-20,10,12,2);//wheel
            fill(38,49,67);
            rect(-20,-16,10,2);
            rect(10,-16,10,2);
            fill(13,31,38);
            rect(-20,-20,10,4,2,2,0,0);
            rect(10,-20,10,4,2,2,0,0);
            fill(c);
            rect(-15,-27,30,5);//forward tail
            fill(0, 0, 0, 50);
            rect(-15,-27,30,5);//forward tail
            fill(c);
            rect(-15,0,30,30,5);//body
            triangle(-7,0,-3,-30,0,0);//front
            triangle(7,0,3,-30,0,0);//front
            rect(-3,-30,6,30,5);//front
            fill(0, 0, 0, 20);
            rect(-15,20,30,10,5);//shadow at tail
            fill(83, 110, 121);
            triangle(-15,3,-15,30,0,30);//grey outline
            triangle(15,3,15,30,0,30);//grey outline
            fill(61, 37, 33);
            rect(-4,10,8,3,0,0,10,10);//window
            rect(-4,0,8,8);//window
            arc(0,0,8,8,180,360);//window
            fill(38, 49, 55);
            quad(-15,20,-15,22,-4.5,22,-5.5,20);//axles
            quad(15,20,15,22,4.5,22,5.5,20);//axles
            fill(54,73,88);
            rect(-23,15,10,12,2);//wheel
            rect(13,15,10,12,2);//wheel
            fill(38,49,67);
            rect(-23,19,10,2);
            rect(13,19,10,2);
            fill(13,31,38);
            rect(-23,15,10,4,2,2,0,0);
            rect(13,15,10,4,2,2,0,0);
            fill(c);
            rect(-18,23,36,10);//tail
            popMatrix();
    },40,54
    ],
    [
        function(x,y,r,c) {
            pushMatrix();
            translate(x,y);
            rotate(r+90);
            noStroke();
            fill(54,73,88);
            rect(-18,-37,8,17,1);//wheel
            rect(10,-37,8,17,1);//wheel
            fill(39,47,66);
            rect(-14,-37,4,17,0,1,1,0);//left shade
            rect(14,-37,4,17,0,1,1,0);//right shade
            fill(0, 0, 0, 65);
            rect(-18,-28,8,8,0,0,1,1);//bottom shade
            rect(10,-28,8,8,0,0,1,1);//bottom shade
            
            fill(c);
            rect(-10,-32,20,10);//body
            rect(-8,-23,16,8);
            rect(-18,-16,36,35);
            rect(-10,18,20,15);
            
            fill(0, 40);
            rect(-10,-32,2,10);//shading
            rect(-10,22,2,10);
            rect(-10,32,20,1);
            triangle(-10,22,-10,20,-8,22);
            quad(0,-32,8,-24,8,24,0,29);
            triangle(8,-24,10,-22,8,-22);
            fill(0, 30);
            beginShape();
            vertex(8,-10);
            vertex(12,-6);
            vertex(12,19);
            vertex(10,19);
            vertex(10,21);
            vertex(8,21);
            endShape();
            fill(0, 30);
            rect(16,-16,2,35);
            
            fill(54,73,88);
            rect(-4,-10,8,17);//window
            ellipse(0,-10,8,8);
            ellipse(0,7,8,8);
            fill(23,36,52);
            rect(0,-10,4,17);
            arc(0,-10,8,8,270,360);
            arc(0,7,8,8,0,90);
            stroke(255, 80);
            strokeWeight(1);
            noFill();
            arc(0,-10,5,5,180,240);
            noStroke();
            
            fill(54,73,88);
            rect(-18,20,8,17,1);//wheel
            rect(10,20,8,17,1);//wheel
            fill(39,47,66);
            rect(-14,20,4,17,0,1,1,0);//left shade
            rect(14,20,4,17,0,1,1,0);//right shade
            fill(0, 0, 0, 65);
            rect(-18,29,8,8,0,0,1,1);//bottom shade
            rect(10,29,8,8,0,0,1,1);//bottom shade
            popMatrix();
    },36,74
    ],
    [
        function(x,y,r,c) {
            pushMatrix();
            translate(x,y);
            rotate(r+90);
            noStroke();
            fill(54,73,88);
            rect(-18,-27,36,12,2);//wheels
            rect(-18,17,36,12,2);//wheels
            
            colorMode(HSB);
            fill(c);
            rect(-16, -39, 32, 78, 6, 6, 4, 4);//main
            fill(0, 40);
            rect(-16, -39, 32, 78, 6, 6, 4, 4);//shadow
            fill(c);
            rect(-14, -37, 28, 19, 5, 5, 0, 0);//hood
            fill(0, 40);
            triangle(8,-32,9,-19,8,-19);
            triangle(-8,-32,-9,-19,-8,-19);
            colorMode(RGB);
            
            fill(83,77,77);
            beginShape();//front windshield dark
            vertex(-14,-18);
            bezierVertex(-7,-21,7,-21,14,-18);
            vertex(10,-10);
            bezierVertex(5,-11,-5,-11,-10,-10);
            endShape();
            
            fill(98,92,92);
            beginShape();//front windshield light
            vertex(-12,-14);
            bezierVertex(-6,-16,6,-16,12,-14);
            vertex(10,-10);
            bezierVertex(5,-11,-5,-11,-10,-10);
            endShape();
            
            fill(255, 40);//windsheild shine
            quad(-3,-20,0,-20,-3,-10,-6,-10);
            quad(3,-20,8,-20,5,-10,0,-10);
            
            fill(83,77,77);//dark side windows
            triangle(14,2,14,-15,7,2);
            triangle(-14,2,-14,-15,-7,2);
            
            fill(98,92,92);//light side windows
            triangle(12,2,12,-10,7,2);
            triangle(-12,2,-12,-10,-7,2);
            
            colorMode(HSB);
            fill(c);
            rect(-11,-10,22,17);
            arc(0,-7,28,10,220,320);
            rect(-14,7,28,30,0,0,2,2);
            colorMode(RGB);
            
            fill(115,109,109);
            rect(-13,7,26,29,0,0,1,1);//trunk
            colorMode(HSB);
            fill(c);
            rect(-13,15,5,15);
            rect(8,15,5,15);
            fill(0, 40);
            rect(-13,15,5,15);
            rect(8,15,5,15);
            colorMode(RGB);
            fill(0, 40);
            rect(-13,7,26,4);//shadows
            rect(-13,27,5,4);
            rect(8,27,5,4);
            
            fill(224,30,39);//tail lights
            rect(7,38,6,1,3);
            rect(-13,38,6,1,3);
            
            fill(255, 255, 255);//head lights
            rect(7,-39,5,1);
            rect(-12,-39,5,1);
            fill(233,127,29);
            quad(12,-39,14,-37,14,-36,12,-38);
            quad(-12,-39,-14,-37,-14,-36,-12,-38);
            
            /*
            fill(112, 111, 112);
            rect(-15, 7, 30, 29, 0, 0, 5, 5);
            fill(102, 101, 102);
            rect(-12, 7, 6, 25, 0, 0, 5, 5);
            rect(-3, 7, 6, 25, 0, 0, 5, 5);
            rect(6, 7, 6, 25, 0, 0, 5, 5);
            fill(178, 236, 240);
            quad(-14, -18, 14, -18, 8, -9, -8, -9);//windshield
            quad(-15, -17, -8, -7, -8, 4, -15, 5);//left window
            quad(15, -17, 8, -7, 8, 4, 15, 5);//right window
            */
            popMatrix();
        },32,78
    ],
    [
        function(x,y,r,c) {
            pushMatrix();
            translate(x,y);
            rotate(r+90);
            scale(0.8);
            noStroke();
            colorMode(RGB);
            fill(88, 76, 81);
            rect(-26,-27,52,15,2);
            rect(-26,17,52,15,2);
            fill(238, 176, 2);
            rect(-23,-40,46,80,10);//outline
            fill(255, 211, 2);
            rect(-20,-36,40,72,10);//inside
            
            fill(238, 176, 2);
            rect(-27,-10,54,5,10);
            
            fill(83, 77, 77);
            beginShape();
            vertex(-20,-10);
            bezierVertex(-10,-15,10,-15,20,-10);//dark window
            vertex(20,20);
            bezierVertex(10,23,-10,23,-20,20);
            endShape();
            
            fill(98, 92, 92);
            beginShape();
            vertex(-15,-7);
            bezierVertex(-10,-12,10,-12,15,-7);//light window
            vertex(15,17);
            bezierVertex(10,20,-10,20,-15,17);
            endShape();
            
            fill(238, 176, 2);
            rect(-23,3,46,2);//window outline
            quad(-23,20,-23,22,0,10,0,8);//window outline
            quad(23,20,23,22,0,10,0,8);//window outline
            quad(-23,-10,-23,-12,0,-2,0,0);//window outline
            quad(23,-10,23,-12,0,-2,0,0);//window outline
            
            fill(255, 211, 2);
            beginShape();
            vertex(-10,-4);
            bezierVertex(-10,-8,10,-8,10,-4);//roof cover
            vertex(10,14);
            bezierVertex(10,17,-10,17,-10,14);
            endShape();
            
            fill(255, 236, 156);
            rect(-6,-2,12,7);
            fill(253, 248, 215);
            rect(-4,-1,8,5);
            fill(0, 0, 0);
            textAlign(CENTER,CENTER);
            textSize(5);
            text("TAXI",0,2);//nameplate
            
            fill(88, 76, 81);
            for (var i = 0; i < 5; i ++) {
                rect(-10+i*4,30-(i%2)*4,4,4);//checkers
            }
            for (var i = 0; i < 7; i ++) {
                rect(-14+i*4,-24-(i%2)*4,4,4);//checkers
            }
            
            fill(222, 32, 34);
            rect(3,37,10,2);//tail lights
            rect(-13,37,10,2);
            
            fill(254, 252, 255);
            rect(3,-39,10,2);//headl lights
            rect(-13,-39,10,2);
            
            colorMode(HSB);
            popMatrix();
        },36,64
    ]
];
var alarm = function(x,y) {
    pushMatrix();
    translate(x,y);
    for (var i = 0; i < 15; i ++) {
        noStroke();
        fill(0, 5);
        triangle(i,-30+i,-25+i,15+i,25+i,15+i);
    }
    
    fill(255);
    noStroke();
    triangle(0,-30,-25,15,25,15);
    strokeWeight(4);
    stroke(254, 101, 43);
    beginShape();
    vertex(2,-28);
    bezierVertex(1,-30,-1,-30,-2,-28);
    vertex(-24,11);
    bezierVertex(-27,16,-20,15,-22,15);
    endShape();
    beginShape();
    vertex(-22,15);
    vertex(22,15);
    endShape();
    beginShape();
    vertex(22,15);
    bezierVertex(19,15,27,16,24,11);
    vertex(2,-28);
    endShape();
    
    fill(12,0,40);
    textSize(30);
    text("!",0,-3);
    popMatrix();
};//Warning sign

var Player = (function() {
    
    Player = function() {
        this.x = width/2;//x
        this.y = width/2;//y
        this.r = -90;//Rotation
        this.s = 0;//Speed
        this.c = random(255);//Color
        this.cg = floor(random(carGraphics.length));
        this.w = carGraphics[this.cg][2];
        this.h = carGraphics[this.cg][1];
        this.crash = false;//Crash
        this.t = 0;//Timer
    };
    
    Player.prototype = {
        
        draw: function() {
            colorMode(HSB);
        carGraphics[this.cg][0](this.x,this.y,this.r,color(this.c, 255, 255));
            colorMode(RGB);
        },
        
    };
    
    return Player;
})();
var player = construct.call(Player);//Player

draw = function() {
    background(0, 202, 142);
    textAlign(CENTER,CENTER);
            textSize(80);
            fill(0, 20);
            text("Crashy Carz",width/2+5,105);
            fill(255, 255, 255);
            text("Crashy Carz",width/2,100);
            
            pushMatrix();
            translate(-152,0);
            noStroke();
            for (var i = 0; i < 15; i ++) {
                fill(0, 8);
                rect(385+i,220+i,150,340,15);
            }
            fill(76,98,111);
            rect(385,220,150,340,15);
            fill(255);
            rect(455,240,10,260);
            rect(415,240,5,50);
            rect(500,240,5,50);
            rect(415,495,5,50);
            rect(500,495,5,30);
            textSize(20);
            text("L",505,539);
            text("60X",460,525);
            colorMode(HSB);
            
            pushMatrix();
            translate(460,390);
            scale(2.8);
            carGraphics[player.cg][0](0,0,-90,color(rColor, 255, 255));
            popMatrix();
            popMatrix();
            carGraphics[0][0](100,270,-42,color((rColor+20)%255, 255, 255));
            carGraphics[1][0](100,426,-42,color((rColor+70)%255, 255, 255));
            carGraphics[2][0](500,270,-128,color((rColor+120)%255, 255, 255));
            carGraphics[3][0](500,426,-128,color(rColor+150, 255, 255));
            colorMode(RGB);
            alarm(100,550);
            alarm(500,550);
};
} //code

   