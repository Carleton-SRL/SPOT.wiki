### ODC_SS.py

<details>
  <summary>Click here for raw code</summary>
 
 ```python
    x1, y1, x2, y2 = box
            cv2.rectangle(image, (x1, y1), (x2, y2), (0, 255, 0), line_thickness)
    cv2.imshow(name, resize_for_display(image, resize_factor))
    cv2.waitKey(0)
    cv2.destroyAllWindows()
    return image

def draw_boxes_overlapping(image, boxes, name):
    # Draw bounding boxes on the image for all contours
    for box in boxes:
        if len(box) == 4:
            x1, y1, x2, y2 = box
            cv2.rectangle(image, (x1, y1), (x2, y2), (0, 255, 0), line_thickness)
    cv2.imshow(name, resize_for_display(image, resize_factor))
    cv2.waitKey(0)
    cv2.destroyAllWindows()
    return image



def process_img(img_to_process, kernol_size_blur, threshold_after_blur, kernol_size_morph_open,
                kernol_size_morph_close):
    # SATURATE, BLUR, THRESHOLD, OPEN MORPH, CLOSE MORPH

    # convert to HSV and extract saturation channel
    sat = cv2.cvtColor(img_to_process, cv2.COLOR_RGB2HSV)[:, :, 1]
    # apply Gaussian blur
    blur = cv2.GaussianBlur(sat, (kernol_size_blur, kernol_size_blur), cv2.BORDER_DEFAULT)
    # threshold
    thresh = cv2.threshold(blur, threshold_after_blur, 255, 0)[1]
    # apply morphology open and close to fill interior regions in the mask and remove external static
    kernel_open = np.ones((kernol_size_morph_open, kernol_size_morph_open), np.uint8)
    opening_morph = cv2.morphologyEx(thresh, cv2.MORPH_OPEN, kernel_open)
    kernel_close = np.ones((kernol_size_morph_close, kernol_size_morph_close), np.uint8)
    opening_and_closing_morph = cv2.morphologyEx(opening_morph, cv2.MORPH_CLOSE, kernel_close)

    output_img = opening_and_closing_morph

    return output_img

def boxes_percentage_difference_size(filtered_rectangles, full_width, similarity_threshold=20):
    # Initialize variables to store indices of similar-sized boxes
    similar_boxes_pairs = []

    # Keep track of the boxes on the left and right
    boxes_on_left = []
    boxes_on_right = []

    for box in filtered_rectangles:
        # Check if the box is on the left or right based on its position relative to half the image width
        if box[2] <= full_width / 2:
            boxes_on_left.append(box)
        elif box[0] >= full_width / 2:
            boxes_on_right.append(box)

    # Loop through the boxes on the left and right to find similar-sized pairs
    for i in range(len(boxes_on_left)):
        for j in range(len(boxes_on_right)):
            box1 = boxes_on_left[i]
            box2 = boxes_on_right[j]

            # Calculate the area of the boxes
            area1 = (box1[2] - box1[0]) * (box1[3] - box1[1])
            area2 = (box2[2] - box2[0]) * (box2[3] - box2[1])

            # Calculate the percentage difference in size
            percentage_difference = abs(area1 - area2) / max(area1, area2) * 100

            # Check if the percentage difference is below the threshold
            if percentage_difference < similarity_threshold:
                similar_boxes_pairs.append((box1, box2))

    # Draw merged bounding boxes on the original image with different colors for each pair
    # for i, pair in enumerate(similar_boxes_pairs):
    #     color = (0, 0, 255 - i * 200)  # Adjust color intensity based on pair index
    #     for box in pair:
    #         x, y, x2, y2 = box
    #         cv2.rectangle(img, (x, y), (x2, y2), color, 6)

    # # Resize the image for display
    # resized_img_with_filtered_boxes = resize_for_display(img, img_red_fact)

    # # Display the image with filtered merged bounding boxes
    # cv2.imshow("Image with Filtered Merged Bounding Boxes", resized_img_with_filtered_boxes)
    # cv2.waitKey(0)
    # cv2.destroyAllWindows()

    # # Save the image with filtered bounding boxes
    # save_image(resized_img_with_filtered_boxes, "original_after_rejected_ARUCO_final")

    return similar_boxes_pairs

########################################################################################################################
# MAJOR functions used in this script
########################################################################################################################
# Main function # 1 - preprocessing before distance estimation
def Intake_image_Adaptive_output_one_boxes(img, show_images, save_img_q):
    # Calibrate Image
    # img_orig = Calibrate_and_resize_image(img, calib_data_path)

    img_orig = img

    if show_images:
        cv2.imshow("image", resize_for_display(img,resize_factor) )
        cv2.waitKey(0)
        cv2.destroyAllWindows()
    if save_img_q:
        save_image(img, "orig_image (1)")

    # get calibrated image dimensions (used later)
    full_height = img_orig.shape[0]
    full_width = img_orig.shape[1]
    orig_dim = (full_height, full_width)

    # Cut off the top percentage (cropped factor) of the image (no information up there)
    cropped_image, cropped_dim = crop_bottom_scaled(img_orig, cropped_factor)

    ####################################################################################################################
    # Adaptive thresholding and other operations to process the image in preparation for contour finding
    processed_img = ADPT_HA.process_img_adaptive(cropped_image, kernol_size_blur,
                                                blockSize_adaptive, C_adaptive, kernol_size_morph_open,
                                                kernol_size_morph_close, min_contour_area, show_images, save_images)

    # processed_img = process_img(cropped_image, kernol_size_blur, threshold_after_blur, kernol_size_morph_open,
    #             kernol_size_morph_close)

    if show_images:
        cv2.imshow("Processed Image (after hayden)", resize_for_display(processed_img.copy(),resize_factor))
    if save_img_q:
        save_image(processed_img, "processed_img (8)")

    # Find the contours that we will then draw bounding boxes around
    # contours = find_contours(processed_img)
    img_with_contours, contours = find_and_draw_contours(cropped_image, processed_img)

    if show_images:
        cv2.imshow("image with contours", resize_for_display(img_with_contours.copy(),resize_factor))
        cv2.waitKey(0)
        cv2.destroyAllWindows()
    if save_img_q:
        save_image(img_with_contours, "image with contours (9)")
    ####################################################################################################################


    # Find bounding boxes
    boxes = find_bounding_boxes(contours)

    if show_images:
        img_with_bounding_boxes = draw_boxes_and_display(cropped_image.copy(), boxes, "bounding boxes")
    if save_img_q:
        save_image(img_with_bounding_boxes, "img_with_bounding_boxes around contours (10)")

    # Remove small boxes
    big_boxes = remove_small_boxes(boxes, min_box_size)

    if show_images:
        image_with_bounding_boxes_small_boxes_cut = draw_boxes_and_display(cropped_image.copy(),
                                                                      big_boxes, "big boxes round 1")
    if save_img_q:
        save_image(image_with_bounding_boxes_small_boxes_cut,
                   "image_with_bounding_boxes_small_boxes_cut (11)")

    ###########################################################################################
    # if no boxes are detected on the far right, remove it, otherwise, leave it.
    no_middle_box = ADPT_HA.middleBoxCheck(big_boxes)
    ###########################################################################################

    if show_images:
        no_middle_box = draw_boxes_and_display(cropped_image.copy(), no_middle_box, "after middle box")
    if save_img_q:
        save_image(no_middle_box, "no_middle_box (12)")
    # Detect and Remove consideration for ArUco Marker Area
    marker_dict = aruco.getPredefinedDictionary(aruco.DICT_4X4_1000)
    parameters_manual = aruco.DetectorParameters()
    parameters_manual.minMarkerDistanceRate = 0.015
    marker_corners, marker_IDs, reject = aruco.detectMarkers(cropped_image, marker_dict, parameters=parameters_manual)
    marker_corners, marker_IDs, reject = aruco.detectMarkers(cropped_image, marker_dict)

    # print('marker corners', marker_corners)
    ####################################################################################################################
    # plot markers and rejects
    img_w_markers = cv2.aruco.drawDetectedMarkers(image=cropped_image.copy(), corners=reject, borderColor=(0, 0, 255))

    if show_images:
        cv2.imshow("Markers_rejected", resize_for_display(img_w_markers, resize_factor))
    if save_img_q:
        save_image(img_w_markers, "rejected_markers_img (13)")

    img_w_markers = cv2.aruco.drawDetectedMarkers(image=cropped_image.copy(), corners=marker_corners, ids=marker_IDs,
                                                  borderColor=(0, 255, 0))

    ####################################################################################################################
    if show_images:
        cv2.imshow("Markers_accepted", resize_for_display(img_w_markers, resize_factor))
        cv2.waitKey(0)
        cv2.destroyAllWindows()
    if save_img_q:
        save_image(img_w_markers, "accepted_markers_img (14)")

    # Remove rectangles near ArUco markers
    filtered_rectangles = filter_rectangles_near_ARUCO(big_boxes, marker_corners)

    if show_images:
        ARCUO_cut = draw_boxes_and_display(cropped_image.copy(), filtered_rectangles,
                                           "after filtered rectangles ArUco")
    if save_img_q:
        save_image(ARCUO_cut, "ARCUO Cut images (15)")

    # Merge All Boxes Left
    # Merge bounding boxes iteratively
    merged_boxes = merge_close_boxes(filtered_rectangles, threshold_distance)

    if show_images:
        merged_boxes_drawn = draw_boxes_and_display(cropped_image.copy(), merged_boxes, "merged boxes")
    if save_img_q:
        save_image(merged_boxes_drawn, "merged_boxes_drawn (16)")
    # Remove small boxes a second time
    actual_big_boxes = remove_small_boxes(merged_boxes, min_box_size_after_merge)

    if show_images:
        snd_round_big_cut = draw_boxes_and_display(cropped_image.copy(), actual_big_boxes,
                                                   "actual_big_boxes (after merged and size cut)")
    if save_img_q:
        save_image(snd_round_big_cut, "snd_round_big_cut (17)")

    if len(actual_big_boxes) > 2:
        merged_boxes_cut = find_closest_boxes_in_size(actual_big_boxes, full_width)
        # merged_boxes_cut = boxes_percentage_difference_size(actual_big_boxes, img, full_width, similarity_threshold=20)
    else:
        merged_boxes_cut = actual_big_boxes  # already down to minimum boxes

    if show_images:
        best_boxes_in_size = draw_boxes_and_display(cropped_image.copy(), merged_boxes_cut,
                                                    "closest boxes in size boxes")
    if save_img_q:
        save_image(best_boxes_in_size, "best_closest_boxes_in_size (18)")

    overlapped_box = ADPT_HA.overlappedBox(merged_boxes_cut, cropped_image.copy(), show_images, save_img_q)

    if show_images:
        overlapped_box_drawn = draw_boxes_and_display(cropped_image.copy(), overlapped_box, "overlapped boxes")
    if save_img_q:
        save_image(overlapped_box_drawn, "overlapped boxes (20)")

    # if show_images:
    #     both_boxes_left_side = draw_boxes_overlapping(cropped_image.copy(), boxes, name)
    # if save_img_q:
    #     both_boxes_left_side = draw_boxes_overlapping(image, boxes, name)

    left_box = find_left_box(overlapped_box)

    # print('left box is:',left_box)

    print("left box",left_box)
    if left_box != 1:
        x1, y1, x2, y2 = left_box
        drawn = cv2.rectangle(cropped_image.copy(), (x1, y1), (x2, y2), (0, 255, 0), line_thickness)

        if show_images:
            cv2.imshow("left box", resize_for_display(drawn, resize_factor))
            cv2.waitKey(0)
            cv2.destroyAllWindows()
        if save_img_q:
            save_image(drawn, "Final Box (21)")

        # print("left box is:", left_box)

        if left_box == 1:
            return img_orig, 1, orig_dim

        # Readjust boxes so the returned box is in original coordinates (before the cropping happened)
        height_to_add = full_height * (1 - cropped_factor)

        top = int(height_to_add + left_box[1])
        bottom = int(height_to_add + left_box[3])

        adjusted_left_box = (left_box[0], top, left_box[2], bottom)

        return img_orig, adjusted_left_box, orig_dim
    else:
        return img_orig, 1, orig_dim


# Actually find the position of the obstacle relative to the camera
def find_position_of_obst(distance_from_camera_plane, box, orig_dim, horiz_FOV):
    H = distance_from_camera_plane / math.sin(
        (math.pi / 2) - (horiz_FOV / 2))  # Length of side of FOV to target (at given distance)

    height, full_width = orig_dim

    width_m = 2 * H * math.sin(horiz_FOV / 2)  # Set theta = 45 degrees, we have H, width is 2 * sin(FOV/2) * H
    width_p = full_width / 2

    left, top, right, bottom = box  # in pixels
    center_x = ((right - left) / 2) + left  # in pixels
    fraction_along_img = center_x / width_p

    ####################################################################################################################
    # print("fraction along image", fraction_along_img)

    m = fraction_along_img * width_m  # NEEDS TO BE CONVERTED TO METERS SOMEHOW
    n = (1 - fraction_along_img) * width_m  # NEEDS TO BE CONVERTED TO METERS SOMEHOW

    D = math.sqrt(((H ** 2) + (n ** 2)) - (2 * H * n * math.cos(horiz_FOV / 2)))

    theta = math.acos(((D ** 2) + (H ** 2) - (n ** 2)) / (2 * D * H))

    x = D * math.sin((horiz_FOV / 2) - theta)
    y = distance_from_camera_plane

    relative_position = (x, y)

    return relative_position

def calibrate_image(img, calib_data_path):
    L_cam_mat = np.load(calib_data_path + '/Left_calibration_matrix.npy')
    L_dist_coef = np.load(calib_data_path + '/Left_distortion_coefficients.npy')
    R_cam_mat = np.load(calib_data_path + '/Right_calibration_matrix.npy')
    R_dist_coef = np.load(calib_data_path + '/Right_distortion_coefficients.npy')

    imgL, imgR = split_image(img)
    img_und_R = cv2.undistort(imgR, R_cam_mat, R_dist_coef)
    img_und_L = cv2.undistort(imgL, L_cam_mat, L_dist_coef)
    Fullframe = np.concatenate((img_und_L, img_und_R), axis=1)

    return Fullframe


def run_code(img, show_images_q, show_final_images_q, save_img_q):

    # To interface with Adrian's codes
    img_processed, adjusted_left_bx, original_dimensions = Intake_image_Adaptive_output_one_boxes(img,
                                                                                    show_images_q, save_img_q)
    if adjusted_left_bx == 1:
        return np.nan, np.nan
    else:
        adjusted_left_bx = ADPT_HA.RatioChecker(adjusted_left_bx)

    # adjusted_left_bx_packaged = [adjusted_left_bx]
    # print('adjusted_left_bx', adjusted_left_bx)
    # print('adjusted_left_bx', adjusted_left_bx_packaged)
    # img_with_adj_box = draw_boxes(img_calib_for_disp, adjusted_left_bx_packaged)
    # cv2.imshow('img_with_adj_box', resize_for_display(img_with_adj_box, scale_percent))
    # cv2.waitKey(0)
    # cv2.destroyAllWindows()

    if adjusted_left_bx == 1:
        return (np.nan, np.nan)
    else:

        left, top, right, bottom = adjusted_left_bx

        box_over_center = check_if_over_center(adjusted_left_bx)

        if box_over_center:
            return np.nan, np.nan
        else:
            # print("before distance calculated")
            # print("Adjusted Left Box", adjusted_left_bx)

            # cv2.imshow("final box", img)
            # cv2.waitKey(0)
            # cv2.destroyAllWindows()

            drawn = cv2.rectangle(img, (left, top), (right, bottom), (0,255,0),8)

            if show_images_q:
                cv2.imshow("final box", resize_for_display(drawn, 55))
                cv2.waitKey(0)
                cv2.destroyAllWindows()

            if save_img_q:
                save_image(drawn, "Final_Box")

            if show_final_images_q:
                cv2.destroyAllWindows()
                cv2.imshow("final box", resize_for_display(drawn, 55))
                cv2.waitKey(1)

            if bottom > 1205:
                bottom = 1205

            distance = SDM_AC.find_obstacle_depth(img_processed, left, top, right,
                                                  bottom, False, False,
                                                  False, False)

            if distance == 1000:
                return (np.nan, np.nan)

            else:
                # print("after distance calculated")
                relative_position = find_position_of_obst(distance, adjusted_left_bx, original_dimensions, field_of_view_horiz)
                relative_position_z = relative_position[1] + 0.22
                relative_position_x = relative_position[0] - 0.07

                relative_position = (relative_position_x, relative_position_z)
                ####################################################################################################################
                # print("Position of obstacle is:", relative_position)

                return relative_position


def check_if_over_center(box):
    left, top, right, bottom = box
    if right > 2208:
        print("box overlaps center, image rejected")
        return True
    elif left <= 2208:
        print("box is good, image accepted", box)
        return False


########################################################################################################################
# ACTUALLY RUNNING THE CODE
########################################################################################################################
# cap = cv2.VideoCapture(1)
# cap.set(cv2.CAP_PROP_FRAME_WIDTH, 2560)
# cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)
# cap.set(cv2.CAP_PROP_FPS, 30)  # Set FPS Rate

# # Create a ZED camera object
# zed = sl.Camera()
#
# # Set configuration parameters
# init_params = sl.InitParameters()
# init_params.camera_resolution = sl.RESOLUTION.HD2K
# init_params.camera_fps = 15
#
# # Open the camera
# err = zed.open(init_params)
# if err != sl.ERROR_CODE.SUCCESS:
#     exit(-1)





# cap = cv2.VideoCapture(1)
# cap.set(cv2.CAP_PROP_FRAME_WIDTH, 4416)
# cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 1242)
# cap.set(cv2.CAP_PROP_FPS, 10)  # Set FPS Rate

# show_images = False
# show_final_images = True
#
# while True:
#     ret, Fullframe = cap.read()
#     if not ret:
#         break  # check if imported correctly
#     # Fullframe = cv2.imread(img_path)
#
#     height = Fullframe.shape[0]
#     width = Fullframe.shape[1]
#
#     # print("height is:", height)
#     # print(width)
#
#     # cv2.waitKey(0)
#
#     position_of_obstacle = run_code(Fullframe, calib_data_path, show_images, show_final_images)
#
#     # cv2.destroyAllWindows()
#     # cv2.imshow("box", resize_for_display(cv2.rectangle(Fullframe, (right, top), (right, bottom), (0, 255, 0), 8),34))
#
#
#     print("Position of the Obsticle is", position_of_obstacle)


show_images = True
save_images = True #FOR IT TO WORK SHOW IMAGES MUST BE TRUE

show_final_images = False

# Read Image
img = cv2.imread(img_path)

print(img.shape)

img = calibrate_image(img, calib_data_path)

position_of_obstacle = run_code(img, show_images, show_final_images, save_images)




# # Read Image
# img = cv2.imread(img_path)
#
# # cv2.imshow("image", resize_for_display(img, 55))
# # cv2.waitKey(0)
# # cv2.destroyAllWindows()
#
# img_calib_for_disp = Calibrate_and_resize_image(img, calib_data_path)
#
# # To interface with Adrian's codes
# img_processed, adjusted_left_bx, original_dimensions = Intake_image_Adaptive_output_one_boxes(img)

# adjusted_left_bx_packaged = [adjusted_left_bx]
# print('adjusted_left_bx', adjusted_left_bx)
# print('adjusted_left_bx', adjusted_left_bx_packaged)
# img_with_adj_box = draw_boxes(img_calib_for_disp, adjusted_left_bx_packaged)
# cv2.imshow('img_with_adj_box', resize_for_display(img_with_adj_box, scale_percent))
# cv2.waitKey(0)
# cv2.destroyAllWindows()

# location = run_code(img, calib_data_path, False)
# print("Position of obstacle is:", location)

# left, top, right, bottom = adjusted_left_bx
#
# # right = 1491
#
# check_box = (left, top, right, bottom)
#
# is_box_over_center = check_if_over_center(check_box)
#
# print("Box is over the center:", is_box_over_center)
#
# distance = SDM_AC.find_obstacle_depth(img_processed, left, top, right,
#                                       bottom, False, False, False)
#
# # print("Distance is:", distance)
#
# position_of_obstacle = find_position_of_obst(distance, adjusted_left_bx, original_dimensions, field_of_view_horiz)
#
# print("Position of obstacle is:", position_of_obstacle)

  ```
</details>

**Purpose**
- This final version of obstacle detection code detects obstacles in camera images, creating bounding boxes around them. It aims to locate obstacles and their sizes relative to the camera's viewpoint, allowing safe navigation for the chaser platform. Additionally, it filters out bounding boxes near ArUco markers to avoid detecting the target platform as an obstacle.

**Inputs**
- Image
   - This image contains the lab environment where the obstacle detection and localization are performed.
- Calibration Data
   - Information about the camera's intrinsic parameters (e.g., distortion coefficients, calibration matrices) to correct lens distortions and ensure accurate measurements.
- Configuration Parameters
   - Parameters for image processing operations, such as blur kernel size, threshold values, morphological operation kernel sizes, minimum contour area, and similarity threshold for box size comparison.
- ArUco Marker Dictionary
   - A predefined dictionary used for detecting ArUco markers, to ignore any detected obstacles near these markers.

**Outputs**
- Processed Image
   - This is the resulting image after undergoing preprocessing steps such as saturation extraction, Gaussian blur, thresholding, and morphological operations.
- Detected Obstacle
   - Information about the position and size of the detected obstacle relative to the camera's viewpoint. This includes the coordinates of the bounding box around the obstacle and its distance from the chaser platform.
- Visualization
   - Optional visualizations, such as images with overlaid bounding boxes around the detected obstacle, images showing rejected ArUco markers, or images illustrating intermediate steps in the obstacle detection.

**[Click here to go BACK](https://github.com/Carleton-SRCL/SPOT/wiki/Getting-Started-with-Computer-Vision)**