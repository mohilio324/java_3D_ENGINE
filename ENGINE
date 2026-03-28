import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyEvent;
import java.awt.event.KeyListener;

public class ENGINE extends JPanel implements KeyListener{


   int Zoffset = 900; //THIS is here to modify how far you are from the projeted image

   //this is the consturtor
   ENGINE(){
         this.addKeyListener(this); 
         this.setFocusable(true);
    }
       
        @Override
        //this is here to stop the compiler from bitching just added it to allow me to implemnt that intefrace
        public void keyReleased(KeyEvent e) {}
    


        @Override
        //redfintion of the interface methods
        public void keyTyped(KeyEvent e) {}
  
     

        @Override

        public void keyPressed(KeyEvent e)
        {int KeyCode = e.getKeyCode();
          if(KeyCode == KeyEvent.VK_UP) {Zoffset -= 30;}// increase the distance by ten
           if(KeyCode == KeyEvent.VK_DOWN) {Zoffset += 30;}
        }

    double angle = 0;

   
    public class Vector {
        double x, y, z;
        Vector(double x, double y, double z) {
            this.x = x; this.y = y; this.z = z;
        }
    }

    public class Matrix {
        double matrix[][];
        Matrix() { matrix = new double[3][3]; }

        Vector MatrixMul(Matrix matrix1, Vector vector1) {
            double x = matrix1.matrix[0][0]* vector1.x + matrix1.matrix[0][1] * vector1.y + matrix1.matrix[0][2] * vector1.z;
            double y = matrix1.matrix[1][0]* vector1.x + matrix1.matrix[1][1] * vector1.y + matrix1.matrix[1][2] * vector1.z;
            double z = matrix1.matrix[2][0]* vector1.x + matrix1.matrix[2][1] * vector1.y + matrix1.matrix[2][2] * vector1.z;

            return new Vector(x, y, z);
        }

        Vector From3Dto2D(Vector vector, double angle) {


           //to be added later as a way to crreate fov camera
           Matrix View_matrix = new Matrix();




            Matrix Rot_matrix = new Matrix();
            double heading = Math.toRadians(angle);
            Rot_matrix.matrix[0][0] = Math.cos(heading);
            Rot_matrix.matrix[0][1] = 0;
            Rot_matrix.matrix[0][2] = Math.sin(heading);
            Rot_matrix.matrix[1][0] = 0;
            Rot_matrix.matrix[1][1] = 1;
            Rot_matrix.matrix[1][2] = 0;
            Rot_matrix.matrix[2][0] = -Math.sin(heading);
            Rot_matrix.matrix[2][1] = 0;
            Rot_matrix.matrix[2][2] = Math.cos(heading);

            Vector rotated_vector = MatrixMul(Rot_matrix, vector);

            // here we will be adding the offset to get away from the camera aka zoom out/in
           
            rotated_vector.z += Zoffset; 

            double scale = 600;
            double x2D = rotated_vector.x / rotated_vector.z * scale;
            double y2D = rotated_vector.y / rotated_vector.z * scale;

            double FinalX_2D = x2D + 400; 
            double FinalY_2D = y2D + 300; // Adjusted for 600 height center

            return new Vector(FinalX_2D, FinalY_2D, 0);
        }
    }

 Vector[] vertices = {
    // Top Pole
    new Vector(0, -150, 0), // 0
    // Ring 1 (Top)
    new Vector(75, -130, 0), new Vector(53, -130, 53), new Vector(0, -130, 75), new Vector(-53, -130, 53),
    new Vector(-75, -130, 0), new Vector(-53, -130, -53), new Vector(0, -130, -75), new Vector(53, -130, -53),
    // Ring 2 (Equator-ish Top)
    new Vector(130, -75, 0), new Vector(92, -75, 92), new Vector(0, -75, 130), new Vector(-92, -75, 92),
    new Vector(-130, -75, 0), new Vector(-92, -75, -92), new Vector(0, -75, -130), new Vector(92, -75, -92),
    // Ring 3 (Equator-ish Bottom)
    new Vector(130, 75, 0), new Vector(92, 75, 92), new Vector(0, 75, 130), new Vector(-92, 75, 92),
    new Vector(-130, 75, 0), new Vector(-92, 75, -92), new Vector(0, 75, -130), new Vector(92, 75, -92),
    // Ring 4 (Bottom)
    new Vector(75, 130, 0), new Vector(53, 130, 53), new Vector(0, 130, 75), new Vector(-53, 130, 53),
    new Vector(-75, 130, 0), new Vector(-53, 130, -53), new Vector(0, 130, -75), new Vector(53, 130, -53),
    // Bottom Pole
    new Vector(0, 150, 0) // 33
};

int[][] edges = {
    // Connect North Pole to Ring 1
    {0,1}, {0,2}, {0,3}, {0,4}, {0,5}, {0,6}, {0,7}, {0,8},
    // Ring 1 Loops
    {1,2}, {2,3}, {3,4}, {4,5}, {5,6}, {6,7}, {7,8}, {8,1},
    // Ring 1 to Ring 2
    {1,9}, {2,10}, {3,11}, {4,12}, {5,13}, {6,14}, {7,15}, {8,16},
    // Ring 2 Loops
    {9,10}, {10,11}, {11,12}, {12,13}, {13,14}, {14,15}, {15,16}, {16,9},
    // Ring 2 to Ring 3
    {9,17}, {10,18}, {11,19}, {12,20}, {13,21}, {14,22}, {15,23}, {16,24},
    // Ring 3 Loops
    {17,18}, {18,19}, {19,20}, {20,21}, {21,22}, {22,23}, {23,24}, {24,17},
    // Ring 3 to Ring 4
    {17,25}, {18,26}, {19,27}, {20,28}, {21,29}, {22,30}, {23,31}, {24,32},
    // Ring 4 Loops
    {25,26}, {26,27}, {27,28}, {28,29}, {29,30}, {30,31}, {31,32}, {32,25},
    // Connect Ring 4 to South Pole
    {33,25}, {33,26}, {33,27}, {33,28}, {33,29}, {33,30}, {33,31}, {33,32}
};



    
    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setColor(Color.GREEN);
        g2.setStroke(new BasicStroke(2));
        
        //this part is used to put a string on the screen
        Graphics2D word = (Graphics2D) g;
        
       
        word.drawString("THE Z OFFSET: "+Zoffset ,50,50);
        word.setStroke(new BasicStroke(4));
        Matrix tool = new Matrix();

        for (int[] edge : edges) {
            Vector v1 = vertices[edge[0]];
            Vector v2 = vertices[edge[1]];

            Vector p1 = tool.From3Dto2D(v1, angle);
            Vector p2 = tool.From3Dto2D(v2, angle);

            g2.drawLine((int)p1.x, (int)p1.y, (int)p2.x, (int)p2.y);
        }
    }

    // THE WINDOW SETUP
    public static void main(String[] args) {
        JFrame frame = new JFrame("3D mehdi");
        ENGINE engine = new ENGINE();//init the engine class with its constructor
        
        frame.add(engine);
        frame.setSize(800, 600);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
        

        
        Timer timer = new Timer(16, e -> {
            engine.angle += 20.0; // Rotate 2 degress per frame
            engine.repaint();
        });
        timer.start();
    }
}
