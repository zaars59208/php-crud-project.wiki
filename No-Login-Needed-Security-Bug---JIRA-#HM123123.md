Go to Reservation.php file, 
find no_login text in reservaion.php file and put the following condition.

`
// this is code
if (isset($user->ID)) {
                echo json_encode(
                    array(
                        'success' => false,
                        'message' => esc_html__('This email already registered, please login first, or try with new email.', 'homey')
                    )
                );
                wp_die();

                //add_filter('authenticate', 'for_reservation_nop_auto_login', 3, 10);
                //for_reservation_nop_auto_login($user);
            } 
`


![image](https://user-images.githubusercontent.com/9641467/232247896-763e019b-5b28-4961-b7be-3aea37ca4e4d.png)
thanks